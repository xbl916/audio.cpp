# Running audio.cpp in Docker

## Table of Contents

- [Prerequisites](#prerequisites)
- [Image Variants](#image-variants)
- [Published Images](#published-images)
- [Build Images locally](#build-images-locally)
- [Usage](#usage)
- [Examples](#examples)

## Prerequisites

- Docker must be installed and running on your system.
- For CUDA:
  - The [NVIDIA container toolkit](https://github.com/NVIDIA/nvidia-container-toolkit) must be installed.
- For Vulkan:
  - The host must expose a working Vulkan device to Docker, typically through `/dev/dri` on Linux.
  - The container user needs access to the host render/video device groups.
- For Rockchip NPU (RKNN):
  - The host must expose the NPU device nodes: `/dev/dri` on a mainline
    (rocket DRM) kernel, `/dev/rknpu` on a vendor BSP kernel, plus `/dev/dma_heap`
    for the shared-buffer allocator.
  - The image is arm64-only (the Rockchip runtime library is), and `.rknn` engines are
    compiled per SoC, so engines must match the board (see `docs/build/rockchip-npu.md`).

## Image Variants

The following image variants are available:

- **full**: Provides the main tools **cli** and **server** and test binaries in one image. When running the container, the first argument selects the tool to execute.

The following backends are supported:
- **cuda12**
- **cuda13**
- **vulkan**
- **cpu**
- **rockchip** (Rockchip NPU; arm64 only, manual or local build)

The following architectures are supported:
- **amd64**
- **arm64**

## Published Images

Docker images are published when a `v*` Git tag is pushed or through the
**Build and publish images and binaries** workflow's manual trigger. Normal branch pushes,
pull requests, and timers do not start builds in this fork. Tag pushes automatically
compile only these two targets, producing two images and two standalone archives:

| Backend | Architecture | Image | GitHub Release archive |
| --- | --- | --- | --- |
| CUDA 12 | linux/amd64 | `ghcr.io/xbl916/audio.cpp:full-cuda12` | `audio-<tag>-bin-linux-amd64-cuda12.tar.gz` |
| CUDA 13 | linux/amd64 | `ghcr.io/xbl916/audio.cpp:full-cuda13` | `audio-<tag>-bin-linux-amd64-cuda13.tar.gz` |

The workflow publishes to `ghcr.io/<owner>/<repository>` in lowercase. CPU, Vulkan,
and arm64 builds are available on demand through the manual inputs below. Select
`rockchip-2.3.2` with `arm64` for the Rockchip backend.

Semantic release tags and manual semver runs also publish images using the
format `<version>-full-<backend>`, e.g. `0.9.7-full-cuda12` or `0.9.7-full-cuda13`.

Images for a specific day/commit can be found in the
[versions](https://github.com/xbl916/audio.cpp/pkgs/container/audio.cpp/versions?filters%5Bversion_type%5D=tagged)
history. The format is `full-<backend>-<date>-<shortsha>`, for example
`full-cuda12-20260725-db7d2c4`.

Pushing a version tag such as `v1.2.3` also publishes `full-cuda12-v1.2.3` and
`full-cuda13-v1.2.3`, while updating the usual `full-cuda12` and `full-cuda13` tags.
The binaries embed version `1.2.3`. Every tag push builds the selected commit.
Use Docker-compatible version tag names containing only letters, digits, underscores,
dots, and hyphens (at most 116 characters).

After committing the changes you want to release, create and push a new tag:

```bash
git tag v1.2.3
git push origin v1.2.3
# After the Docker workflow succeeds:
docker pull ghcr.io/xbl916/audio.cpp:full-cuda12-v1.2.3
```

### Standalone Linux CUDA archives

The workflow packages the executables already compiled inside each CUDA amd64
image, with no second compilation. After image builds and publication succeed, it
creates or updates the matching GitHub Release with both archives and SHA-256
checksum files. Tags containing a hyphen create a prerelease when no release exists.

Each archive includes `audiocpp_cli`, `audiocpp_server`, `audiocpp_model_manager`,
project shared libraries, resolved CUDA/system runtime libraries,
`model_specs/`, `tools/`, version metadata, and dependency instructions. Top-level
launchers locate the bundled libraries. NVIDIA driver libraries and glibc remain
host dependencies; model weights are downloaded separately.

Requirements: Linux amd64 with Ubuntu 24.04 / glibc 2.39 or a compatible newer
system, and an NVIDIA driver compatible with the packaged CUDA version (currently
12.9.2 or 13.3.0). Docker and the CUDA compiler/toolkit are not required to run the
archive. Install `ffmpeg` for non-WAV ASR uploads; model-management features may
also require `python3`, `curl`, and `ca-certificates`.

```bash
# Example: replace v1.2.3 with the desired new release tag.
gh release download v1.2.3 --repo xbl916/audio.cpp \
  --pattern 'audio-v1.2.3-bin-linux-amd64-cuda12.tar.gz*'
sha256sum --check audio-v1.2.3-bin-linux-amd64-cuda12.tar.gz.sha256
tar -xzf audio-v1.2.3-bin-linux-amd64-cuda12.tar.gz
cd audio-v1.2.3-bin-linux-amd64-cuda12
./audiocpp_server --config /absolute/path/to/server.json
```

Use the top-level launchers instead of invoking the files in `bin/` directly.
Manual runs on a branch retain archives as Actions artifacts; manual runs on a
version tag also upload archives for the selected CUDA amd64 backends to that
Release. CPU, Vulkan, and arm64 selections continue to produce images only.
Existing tags retain their original workflow, so this packaging applies to new
tags containing the updated configuration.

### Manual builds for other targets

Use `gh workflow run` after authenticating GitHub CLI. The `backends` input accepts
`cpu,cuda12,cuda13,vulkan,rockchip-2.3.2`; `architectures` accepts `amd64,arm64`. Values are
comma-separated and Rockchip builds only for arm64.
Defaults are `cuda12,cuda13` and `amd64`. Manual runs always build the selected ref.

```bash
# CPU and Vulkan, amd64 only, from the current main branch:
gh workflow run docker.yml --repo xbl916/audio.cpp --ref main \
  -f backends=cpu,vulkan -f architectures=amd64

# Both CUDA versions, with amd64 and arm64 images:
gh workflow run docker.yml --repo xbl916/audio.cpp --ref main \
  -f backends=cuda12,cuda13 -f architectures=amd64,arm64

# CPU, arm64 only:
gh workflow run docker.yml --repo xbl916/audio.cpp --ref main \
  -f backends=cpu -f architectures=arm64

# All four backends on both architectures (the previous full build):
gh workflow run docker.yml --repo xbl916/audio.cpp --ref main \
  -f backends=cpu,cuda12,cuda13,vulkan -f architectures=amd64,arm64

# Build selected targets from a version tag that contains this workflow:
gh workflow run docker.yml --repo xbl916/audio.cpp --ref v1.2.3 \
  -f backends=cpu,vulkan -f architectures=amd64,arm64
```

A tag ref supplies the embedded version and creates versioned image tags for the
selected backends. A branch ref defaults to embedded version `dev`; use
`-f version=1.2.3` to embed that version and publish the corresponding semver image alias. Each published backend's
manifest contains exactly the selected architectures, replacing the previous manifest
for the same image tag. Unselected backends are not updated.

The selected ref must contain the updated workflow. For example, the existing
`v0.7.3` tag still contains the previous workflow, which builds all eight combinations;
use `main` or a newer release tag for these selection inputs.

### Checking the trigger

The tag must be pushed to GitHub; creating it locally does not start a build. Check
the workflow's event in Actions: `push` means an automatic tag build, while
`workflow_dispatch` means a manual run. A successful manual run verifies the build
but does not verify that the push trigger fired.

### Optional compile checks

The Windows, Linux, macOS, Nix, and server memory checks are manual-only. They do
not publish Docker images. Run a specific check from the current main branch:

```bash
gh workflow run windows-build.yml --repo xbl916/audio.cpp --ref main
gh workflow run linux-build.yml --repo xbl916/audio.cpp --ref main
gh workflow run mac-build.yml --repo xbl916/audio.cpp --ref main
gh workflow run nix-build.yml --repo xbl916/audio.cpp --ref main
gh workflow run server-memory-guard.yml --repo xbl916/audio.cpp --ref main
```

### Optional binary release packages

Tag pushes trigger the two CUDA images and their Linux amd64 archives described
above. The separate **Binary release (manual)** workflow builds the broader native
Windows/Linux/macOS packages and must be started explicitly.
It does not build Docker images. Use a ref containing this updated workflow:

```bash
# Build native packages without publishing a GitHub Release:
gh workflow run release.yml --repo xbl916/audio.cpp --ref main \
  -f version=1.2.3 -f publish=false

# Build and publish native packages for a release tag:
gh workflow run release.yml --repo xbl916/audio.cpp --ref v1.2.3 \
  -f version=1.2.3 -f publish=true
```

The `publish` input defaults to false, including when a tag ref is selected.
Existing tags keep the workflow files they originally contained; `v0.7.3-2` still
contains the old automatic binary-release trigger. New tags must include the
commit that makes binary releases manual-only.


## Build Images locally

If you would like to build the images locally, you can use the available
Dockerfiles in `.devops`.

### CUDA

Build with the default CUDA 12.x version. See `.devops/cuda.Dockerfile`.

```bash
docker build -f .devops/cuda.Dockerfile -t local/audio.cpp:full-cuda12 .
```

Build with a specific CUDA version, for example 13.3.0:

```bash
docker build -f .devops/cuda.Dockerfile -t local/audio.cpp:full-cuda13 --build-arg CUDA_VERSION=13.3.0 .
```

Build for a specific set of GPU architectures (e.g. for faster, less portable builds):

```bash
docker build -f .devops/cuda.Dockerfile -t local/audio.cpp:full-cuda12 --build-arg CUDA_DOCKER_ARCH="86;89" .
```

### Vulkan

```bash
docker build -f .devops/vulkan.Dockerfile -t local/audio.cpp:full-vulkan .
```

### CPU

```bash
docker build -f .devops/cpu.Dockerfile -t local/audio.cpp:full-cpu .
```

### Rockchip NPU (RKNN)

Arm64 only (the Rockchip runtime library is aarch64): build on the board, on an
arm64 runner, or under binfmt emulation. The build stage downloads `librknnrt.so`
and its headers from the pinned `airockchip/rknn-toolkit2` tag (an ARG, with a
sha256 pin), so the runtime version is explicit and the engines you install must
be converted with the matching toolkit version.

```bash
docker build --platform linux/arm64 -f .devops/rockchip.Dockerfile -t local/audio.cpp:full-rockchip .
```

## Usage

For CLI use, mount the model directory `<models-dir>` into the container.
An additional `<output-dir>` should be mounted for tasks that write files.

### CUDA

```bash
docker run --rm --gpus all -v "<models-dir>:/models:ro" ghcr.io/xbl916/audio.cpp:full-cuda12 <cli|server> --model /models/<model> <...>
```

### Vulkan

```bash
docker run --rm --device /dev/dri \
  --group-add "$(getent group render | cut -d: -f3)" \
  --group-add "$(getent group video | cut -d: -f3)" \
  -v "<models-dir>:/models:ro" \
  ghcr.io/xbl916/audio.cpp:full-vulkan \
  <cli|server> --backend vulkan --model /models/<model> <...>
```

### Native WebUI

For the native WebUI with model downloads and dynamic model management, mount a
writable model directory and expose the server port:

```bash
docker run --rm --gpus all \
  -p 8080:8080 \
  -v "<models-dir>:/app/models" \
  ghcr.io/xbl916/audio.cpp:full-cuda12 \
  server --ui --ui-management --host 0.0.0.0 --port 8080 --backend cuda
```

For Vulkan, expose the host render device and use the Vulkan backend:

```bash
docker run --rm --device /dev/dri \
  --group-add "$(getent group render | cut -d: -f3)" \
  --group-add "$(getent group video | cut -d: -f3)" \
  -p 8080:8080 \
  -v "<models-dir>:/app/models" \
  ghcr.io/xbl916/audio.cpp:full-vulkan \
  server --ui --ui-management --host 0.0.0.0 --port 8080 --backend vulkan
```

Open `http://127.0.0.1:8080` on the host. Use a writable mount when the UI
should download or prepare models. For a read-only model directory, omit
`--ui-management` or mount the directory as read-only and load only models that
already exist in the configured path.

### CPU

```bash
docker run --rm -v "<models-dir>:/models:ro" ghcr.io/xbl916/audio.cpp:full-cpu <cli|server> --model /models/<model> <...>
```

### Rockchip NPU (RKNN)

Pass the NPU device nodes (straced on an RK3588 board: the driver opens the DRM
cards on a mainline kernel; a vendor BSP kernel exposes `/dev/rknpu` — add that
`--device` there) and name the per-SoC engines in the family's `exec_plan`.
Prebuilt RK3588 engines install next to the family weights through the model
manager, so a bare file name resolves:

```bash
docker run --rm --device /dev/dri --device /dev/dma_heap \
  -v "<models-dir>:/app/models" \
  local/audio.cpp:full-rockchip \
  cli --task tts --family piper_tts --model /app/models/<model>.gguf \
  --session-option 'piper_tts.exec_plan={"decoder":{"impl":"rknn","artifacts":{"main":"<decoder>.rknn"}}}' \
  --text "<text>" --out /app/models/out.wav
```

Without the device nodes the run fails loudly — `rknn_init failed with code -1`
on the first plan step — rather than falling back silently.

See the fully working [examples](#examples) below.

## Optional model runtime dependencies

Models such as Kokoro require eSpeak-ng inside the container; installing it on
the host is not enough. CPU, CUDA and Vulkan users can follow the
[eSpeak-ng Docker instructions](espeak_phonemizer.md#docker) to build a derived
image with the shared library, dependencies and data. Rockchip images already
include eSpeak-ng. Japanese Kokoro also requires MeCab and matching dictionary
resources, as described in that guide.

## Examples

Examples for Docker, including CUDA and CPU, are available in `examples/docker`.

### CLI

The **[examples](../examples/docker/cli/EXAMPLE.md)** in `examples/docker/cli`
demonstrate how to run the audio.cpp CLI with `docker run`. The examples include:

- **PocketTTS:** Text-to-Speech
- **Qwen3-TTS:** Text-to-Speech with Voice Cloning

### Server

The **[examples](../examples/docker/server/EXAMPLE.md)** in `examples/docker/server`
demonstrate how to run the audio.cpp server with `docker compose`. The examples include:

- **PocketTTS:** Text-to-Speech
- **Qwen3-TTS:** Text-to-Speech with Voice Cloning
