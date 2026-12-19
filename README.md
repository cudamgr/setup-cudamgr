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

## The GCC that ships with the runner is too new for CUDA

`ubuntu-latest` carries a GCC newer than CUDA accepts. CUDA 12.6's `host_config.h`
stops at GCC 13:

```
#error -- unsupported GNU version! gcc versions later than 13 are not supported!
```

This is a property of the runner image, not of this action, and `cudamgr doctor`
reports it before you download anything — `.data.system_info.compiler.is_compatible`
is `false` on such a host. Two ways out:

```yaml
# compile anyway; CUDA is warning about an untested host compiler, not a broken one
- run: nvcc -allow-unsupported-compiler hello.cu -o hello

# or install a GCC the toolkit accepts (needs sudo; this action does not use it)
- run: sudo apt-get install -y gcc-13 g++-13
- run: nvcc --compiler-bindir /usr/bin/gcc-13 hello.cu -o hello
```

Neither is hidden from you: the step summary prints the runner's compiler and
whether the toolkit agrees with it.

## Platforms

Linux (`ubuntu-latest`) and Windows (`windows-latest`). macOS is not supported,
because NVIDIA stopped shipping a modern CUDA toolkit for it after 10.2. `x86_64`
only: NVIDIA publishes no redistributables for `aarch64`, so this refuses rather
than downloading something that cannot run.

## Licence

Apache-2.0, same as CudaMgr.
