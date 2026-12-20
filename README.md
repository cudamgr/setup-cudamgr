# Setup CudaMgr

[![test](https://github.com/cudamgr/setup-cudamgr/actions/workflows/test.yml/badge.svg)](https://github.com/cudamgr/setup-cudamgr/actions/workflows/test.yml)

Install [CudaMgr](https://github.com/cudamgr/cudamgr) and CUDA toolkits on a GitHub
runner. No root, no system-wide installer, no `sudo apt install` of a 5 GB package,
and nothing to uninstall afterwards because everything lands under `$HOME`.

```yaml
- uses: cudamgr/setup-cudamgr@v1
  with:
    cuda: 12.6

- run: nvcc --version
- run: python -c "import torch; print(torch.version.cuda)"
```

That is the whole integration. Later steps get `CUDA_HOME`, `CUDA_PATH`,
`LD_LIBRARY_PATH` and `nvcc` on `PATH`, so `nvcc`, CMake's `FindCUDAToolkit`,
`torch.utils.cpp_extension` and `cupy` all work without another line.

## Why this exists

Installing CUDA in CI usually means one of:

- `nvidia/cuda` containers, which work but cannot be combined with anything else
  in your image and pin you to a container build;
- `Jimver/cuda-toolkit`, which downloads NVIDIA's `.run` files and needs `sudo`
  plus a full toolkit (2-4 GB) per job;
- a distro package, which gets you the distro's version and nothing else.

CudaMgr downloads NVIDIA's own redistributables, checks each against the SHA256
NVIDIA publishes, and unpacks them under `$HOME/.cudamgr`. The `minimal` profile
is about 85 MB, so a job that only needs `nvcc` and the headers pays for that and
not for 3 GB.

## Inputs

| Input | Default | Notes |
|---|---|---|
| `cudamgr-version` | `latest` | A release such as `0.5.0`, or `latest` |
| `cuda` | *(empty)* | Space-separated versions, e.g. `12.6` or `11.8 12.6`. Empty installs only the binary |
| `cuda-default` | last of `cuda` | Which version later steps should find first |
| `profile` | `minimal` | `minimal` (~85 MB), `toolkit` (~1.1 GB), `full` (~3.3 GB) |
| `github-token` | `${{ github.token }}` | Used only to resolve `latest`, to avoid the unauthenticated rate limit |

## Outputs

| Output | Meaning |
|---|---|
| `version` | The CudaMgr version installed |
| `cuda-home` | Absolute path of the activated toolkit |
| `cuda-version` | The activated CUDA version |

```yaml
- uses: cudamgr/setup-cudamgr@v1
  id: cuda
  with:
    cuda: 11.8 12.6
    cuda-default: 11.8

- run: echo "building against ${{ steps.cuda.outputs.cuda-version }} at ${{ steps.cuda.outputs.cuda-home }}"
```

## Two toolkits in one job

List both. The last one is activated, and `cudamgr` can switch mid-job, which is
the case this tool exists for:

```yaml
- uses: cudamgr/setup-cudamgr@v1
  with:
    cuda: 11.8 12.6

- name: Build against 11.8
  run: |
    cudamgr use 11.8
    eval "$(cudamgr env)"
    nvcc --version

- name: Build against 12.6
  run: |
    cudamgr use 12.6
    eval "$(cudamgr env)"
    nvcc --version
```

`eval "$(cudamgr env)"` rewrites `PATH` and `LD_LIBRARY_PATH` in place and strips
the previous activation first, so switching repeatedly does not stack entries.

## What it costs

The `minimal` profile measured 82.5 MB across 6 components for 12.6. The step
summary prints the runner's GPU, driver and the newest CUDA that driver supports,
and that output is a JSON document from `cudamgr doctor --json`, so a job can gate
on it before spending anything:

```yaml
- uses: cudamgr/setup-cudamgr@v1        # binary only, no toolkit
- name: Decide
  run: cudamgr doctor --json | jq -e '.data.compatibility_status != "Incompatible"'
```

Hosted runners have no GPU, so `doctor` reports no driver and CUDA still installs
and compiles — it just cannot execute kernels. For that you need a GPU runner.

## Compiling on the runner: two walls, not one

`ubuntu-latest` cannot compile CUDA 12.6 out of the box, and the obstacle is not
only the compiler version. Two separate things stop `nvcc`, and only the first
one is fixable on the runner.

**Wall 1 — the GCC version check.** `host_config.h` rejects anything past GCC 13:

```
#error -- unsupported GNU version! gcc versions later than 13 are not supported!
```

Install a GCC it accepts and this wall is gone:

```yaml
- run: sudo apt-get install -y g++-13
- run: nvcc -ccbin g++-13 hello.cu -o hello
```

**Wall 2 — glibc's math headers.** At glibc 2.41 and newer, CUDA 12.6's
`math_functions.h` and glibc's `bits/mathcalls.h` disagree about `noexcept` on
`rsqrt`, `cospif`, `sinpif` and friends. Every host compiler hits it, including
the GCC 13 from wall 1:

```
/usr/include/x86_64-linux-gnu/bits/mathcalls.h(206): error:
    exception specification is incompatible with that of previous function "rsqrt"
```

Measured, same program, same toolkit:

| glibc | GCC 13 | GCC 14/15 | `nvcc -ptx` |
|---|---|---|---|
| 2.39 (`ubuntu:24.04`) | compiles, links, runs | `__bf16` error | ok |
| 2.41 (`ubuntu:25.04`) | fails | fails | fails |
| 2.42 (`ubuntu:25.10`) | fails | fails | fails |

There is no flag for wall 2. `-std=c++17`, `--expt-relaxed-constexpr`,
`-D__CUDA_NO_MATH_FUNCTIONS__` and `-Xcompiler -fno-exceptions` were each tried
and none of them help; `-ptx` does not dodge it either, because the host
preprocessor runs even for device-only output.

### What to do instead: compile in an image whose libc CUDA understands

This is what the action's own test does, and it is what you will do on any
rolling-release distro:

```yaml
- uses: cudamgr/setup-cudamgr@v1
  with: { cuda: 12.6 }
- run: |
    docker run --rm -v "$CUDA_HOME:/cuda:ro" -v "$PWD:/src" -w /src ubuntu:24.04       bash -c 'apt-get update -qq && apt-get install -y -qq g++-13 &&
               PATH=/cuda/bin:$PATH nvcc -ccbin g++-13 hello.cu -o hello'
```

`-allow-unsupported-compiler` is **not** an alternative. It silences wall 1 and
then fails inside libstdc++ on the `__bf16` type CUDA cannot parse, on GCC 14 and
15 alike — a different error message, not a build.

The one thing this action can do for you is answer the question before you
download: `cudamgr doctor --json` reports
`system_info.compiler.is_compatible: false` on a host like this, and the step
summary prints the compiler and the verdict.

## Platforms

Linux (`ubuntu-latest`) and Windows (`windows-latest`). macOS is not supported,
because NVIDIA stopped shipping a modern CUDA toolkit for it after 10.2. `x86_64`
only: NVIDIA publishes no redistributables for `aarch64`, so this refuses rather
than downloading something that cannot run.

## Licence

Apache-2.0, same as CudaMgr.
