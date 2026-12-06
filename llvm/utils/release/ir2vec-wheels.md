# Publishing the `ir2vec` Python wheels

The `ir2vec` bindings (`llvm/tools/llvm-ir2vec/Bindings`) are published to PyPI
from the `llvmorg-*` release tag, next to `lit` (see
`.github/workflows/release-tasks.yml`).

| Piece | File |
|---|---|
| Build manylinux wheels (one per CPython) | `llvm/utils/release/build-ir2vec-wheels.sh` |
| Reusable build + clean-image test workflow | `.github/workflows/release-ir2vec-wheels.yml` |
| Build on every tag, publish on non-RC tags | `build-ir2vec-wheels` / `publish-ir2vec` in `release-tasks.yml` |
| Hash-locked tool pins | `llvm/utils/release/ir2vec-wheel-{driver,target}-requirements.txt` (`.in` = inputs) |

`Bindings/requirements.txt` stays the pin for the ml-compiler-opt buildbots; the
wheel build uses its own pins so the two can move independently.

## Building locally

    docker run --rm -v $PWD:/src:ro -v /tmp/b:/build -v /tmp/out:/out \
      quay.io/pypa/manylinux_2_28_x86_64 \
      /src/llvm/utils/release/build-ir2vec-wheels.sh --src /src \
        --build-dir /build --out-dir /out

LLVM is configured once (minimal: host target, no tests); only the extension
module is rebuilt per Python. `--version 25.1.0` / `25.1.0-rc1` must match
`cmake/Modules/LLVMVersion.cmake`; without it an `X.Y.Z.dev0` wheel is built.

## One-time setup (not done by this change)

1. GitHub repository admins create the environment `pypi-ir2vec` *before* the
   publish job is merged, with a deployment rule limited to tags `llvmorg-*`.
2. A PyPI owner registers a trusted publisher for the project:
   repository `llvm/llvm-project`, workflow `release-tasks.yml`, environment
   `pypi-ir2vec`. The in-tree `pyproject.toml` `name` must equal that project.

## Recovery

* **Build failed on a tag:** nothing was published. Fix on `main`, backport to
  the release branch; the next tag publishes.
* **Publish failed before uploading:** re-run the `publish-ir2vec` job if the
  cause was transient; otherwise fix the workflow on `main` and backport.
* **Partially uploaded:** re-run `publish-ir2vec` (`skip-existing` uploads the
  rest).
* **Manual upload:** a PyPI project maintainer downloads the `ir2vec-wheels`
  artifact of the tag's run (never a locally built wheel), checks the hashes
  against the run log, and uploads with `twine` using a short-lived,
  project-scoped token.
* **Bad wheel published:** yank that release on PyPI and fix forward in the next
  tag. Files can never be deleted and re-uploaded under the same name.
