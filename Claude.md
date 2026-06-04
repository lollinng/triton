# Triton

This is Triton with AMD gfx1250 GPU support.

## Build and install

### Build pip package

Triton depends on LLVM/MLIR. There are LLVM builds at different commits under `/data/ci/llvm`.

To build this project with `pip`, need to source venv under `.venv/` to activate the env, and then

```
LLVM_COMMIT=$(cat cmake/llvm-hash.txt | cut -c 1-8)
LLVM_LIBRARY_DIR=/data/ci/llvm/${LLVM_COMMIT}-release LLVM_SYSPATH=/data/ci/llvm/${LLVM_COMMIT}-release \
  TRITON_BUILD_WITH_CCACHE=true TRITON_BUILD_WITH_CLANG_LLD=true \
  pip install --no-build-isolation .
```

### Build C++ project

To only build C++ part, can `cd` into `build/cmake.*` and then `ninja`.

## Run and test

When running Python tests with `PYTHONPATH=./python`, the `libtriton` shared object under `python/triton/_C/` must match the last build. A `pip install` (or `pip install -e .`) copies the freshly built extension there automatically; if you see missing `triton._C.libtriton.amd` attributes, rebuild and reinstall.

For lit test, can do `lit -v .` inside `build/cmake.*/test`.

### Run gfx1250 runtime test

To run runtime test with a gfx1250 environment, after sourcing venv, need to

```
source /data/ci/ffm/rocdtif-7.12-am+ffmlite-mi400-r4.03/ffmlite_env.sh
```

## Build custom LLVM

LLVM codebase is at ~/llvm. After checking out a specific commit, do `ninja` in
~/build/mlir-release to build. And then can set `LLVM_LIBRARY_DIR` and
`LLVM_SYSPATH` to ~/build/mlir-release to rebuild Triton with custom LLVM.
