# Setup: Linux (NVIDIA)

Use this guide when you run the provider client natively on Linux with an NVIDIA GPU. For example, **flockadoo-flock1** on a workstation. You need at least **32 GB** of system memory and **24 GB** of VRAM for approved vLLM models.

## Quick install (recommended)

1. Get your provider API key — see [Sign up and create a flock](../getting-started/signup.md).
2. Run the install script:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/flockadoo/flockadoo/main/scripts/install.sh | bash
   ```

The [setup wizard](setup.md) offers **vLLM** (the default) or **llama.cpp**. It installs the one you pick if it is missing, offers to replace a release that is too old (see [Supported engine versions](setup.md#supported-engine-versions)), and shows which models fit this GPU. Re-run anytime:

```bash
flockadoo setup
```

3. Start the client:

   ```bash
   flockadoo
   ```

Default config: `~/.config/flockadoo/config.yaml`. Logs: `~/.local/state/flockadoo/log`.

## NVIDIA GPU

- At least **32 GB** of system memory.
- At least **24 GB** of VRAM (for example RTX 3090 or RTX 4090).
- Install the [NVIDIA driver](https://www.nvidia.com/drivers) so `nvidia-smi` is on `PATH`. The wizard will not offer vLLM or llama.cpp if `nvidia-smi` is missing.
- The client uses `nvidia-smi` for GPU name, VRAM, and utilization in the health report. Utilization above **20%** sets the GPU busy flag in that report. A new request is rejected when an inference slot is full. See [How it works](how-it-works.md).
- The install script does not install the driver.

## llama.cpp

vLLM serves several requests at once and is the better choice for most Linux machines. Pick llama.cpp for a model that has a llama.cpp (GGUF) build and suits a single GPU.

The wizard downloads llama.cpp's CUDA build into `~/.local/share/flockadoo/llama.cpp` (about 850 MB) and serves on `http://127.0.0.1:8081`. The CUDA libraries come with it, so you do not install a CUDA toolkit. You need:

- NVIDIA driver **570** or newer on x64, **580** or newer on arm64 (for example a DGX Spark).
- glibc **2.38** or newer, which Ubuntu 24.04 has and Ubuntu 22.04 does not. Check yours with `getconf GNU_LIBC_VERSION`. On an older system, setup stops before the download; build llama.cpp yourself instead.

### Build llama.cpp yourself

Use this on an older Linux, or if you prefer your own build. You need the CUDA toolkit, CMake and a C++ compiler. Build release **b13501** or newer:

```bash
git clone --depth 1 --branch b13501 https://github.com/ggml-org/llama.cpp
cd llama.cpp
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j --target llama-server
```

Then put `build/bin/llama-server` on your `PATH`, or set both of these in `config.yaml`:

```yaml
provider:
  engine: "llama_cpp"
  engine_bin: "/home/you/llama.cpp/build/bin/llama-server"
```

Run `flockadoo setup` and pick llama.cpp. It uses your build and does not download one. A build that setup installed earlier in `~/.local/share/flockadoo/llama.cpp` is used before one on the `PATH`.

## Blackwell GPUs

vLLM on a GPU with compute capability **10.0** or higher also needs FlashInfer kernels. That includes datacenter Blackwell and RTX 50-series. Hopper (**9.0**), Ada, and Ampere (for example an RTX 3090 or RTX 4090) skip this step.

When the wizard installs vLLM, it reads compute capability from `nvidia-smi`. At **10.0** or higher it prints **Blackwell GPU detected. Downloading FlashInfer kernels...** and downloads the kernels before setup continues. If that download fails, setup stops with **vLLM kernel download failed**.

If `nvidia-smi` cannot report compute capability, setup prints **Skipping vLLM kernel download** and continues. On a Blackwell GPU, vLLM can then fail to start. Fix `nvidia-smi`, then run `flockadoo setup` again.

Check the value yourself:

```bash
nvidia-smi --query-gpu=compute_cap --format=csv,noheader
```

## Manual install from source

1. **Go:** Install Go 1.22 or higher.
2. **Clone and build:**

   ```bash
   git clone https://github.com/flockadoo/flockadoo.git
   cd flockadoo
   go build -o flockadoo ./cmd
   ```

3. Run **`flockadoo setup`** so it writes config and can install the engine. Do not copy `config.yaml.example` by hand unless you are skipping the wizard on purpose.
4. **Run:**

   ```bash
   ./flockadoo --config ~/.config/flockadoo/config.yaml
   ```

The client opens an outbound connection to Flockadoo. No need to install ngrok or open firewall ports.

## Team Flocks

Linux is the only platform for a Team Flock. Setup downloads **winglink**, may ask for your password (`winglink needs root to create winglink0`), and prints **Winglink address** when this machine is on the private network. It does not start vLLM. See [Team Flocks](../provider/team-flocks.md).

## Related

- [Setup wizard](setup.md)
- [Team Flocks](../provider/team-flocks.md)
- [Installation](../getting-started/installation.md)
- [Configuration](configuration.md)
- [Setup: macOS](setup-mac.md)
- [Setup: Windows](setup-windows.md)
