# Setup wizard

The install script places the binary, then runs **`flockadoo setup`**. That wizard is how you pick an engine, install it if it is missing, choose an [approved model](approved-models.md) that fits this machine, and write `~/.config/flockadoo/config.yaml`.

You do **not** need to install vLLM, vLLM Metal, or llama.cpp by hand. The wizard does that, downloads the model at its approved commit, then can start the engine.

Re-run anytime you want to change engine, model, or API key:

```bash
flockadoo setup
```

Re-running updates those fields and leaves server and logging settings in place.

If you have not installed the client yet, start with [Installation](../getting-started/installation.md).

## What the wizard asks

1. **Provider API key or join code** — the prompt label. The key is on **My Flocks** → **Settings**. Required. See [Sign up and create a flock](../getting-started/signup.md). A **join code** (`join-…`) goes in this same field. Setup then joins that Team Flock as a worker and does not ask you to pick an engine or a model. See [Joining a flock](../provider/joining-a-flock.md).
2. **Inference engine** — vLLM or llama.cpp on Linux, vLLM Metal or llama.cpp on Apple Silicon, or llama.cpp on Windows.
3. **Install if missing** — if the engine is not on the machine, the wizard offers to install it. On Linux, a GPU with compute capability **10.0** or higher (Blackwell, including RTX 50-series) also downloads FlashInfer kernels during the vLLM install. See [Setup: Linux](setup-linux.md).
4. **Model** — fetches the approved catalog, **keeps only rows tagged for this engine** (`engines`), scores the rest against this GPU or unified memory, and lists rows that should fit (`runs_well`, `fits`, `tight`). Pick a number from the table. Windows only shows builds that include `llama_cpp`. See [Approved model builds](approved-models.md).
5. **Start now** — downloads the model at its approved commit, with progress and a disk-space check, then starts the engine on it and waits until it is healthy. If you say no, download it later with `flockadoo model download`. See [Downloading models](downloading-models.md).

It then writes config (`engine`, `provider_type`, `llm_url`, `model`, `auto_start`, `engine_bin`, and any catalog serve flags such as `max_model_len`) and prints how to start the client.

!!! warning

    **Start the engine the way setup would.** Auto-start only replays what is already in `config.yaml`. The client does **not** re-read catalog serve flags at runtime or restart a process that is already bound.

    - Prefer **`flockadoo setup`**. It writes the flags and can start the engine.
    - If you start vLLM, vLLM Metal, or llama.cpp yourself, use the command setup printed (same `max_model_len`, YaRN, and tool parser when the catalog has them). llama.cpp uses `-c` for context and `--jinja` when a parser is set.
    - If the catalog row has **no** `tool_call_parser`, do **not** pass `--enable-auto-tool-choice`. That model does not use Flockadoo tool calling.
    - After you change model or catalog flags, **stop the engine** and re-run setup. A process already listening on `llm_url` is left as-is.

## Engines by platform

| OS | Engine | Default URL |
| --- | --- | --- |
| **Linux** | vLLM, or llama.cpp (both need `nvidia-smi`) | `http://127.0.0.1:8000` or `:8081` |
| **macOS** (Apple Silicon) | vLLM Metal, or llama.cpp | `http://127.0.0.1:8000` or `:8081` |
| **Windows** (64-bit) | llama.cpp (needs `nvidia-smi`) | `http://127.0.0.1:8081` |

Intel Macs are not supported.

On a Team Flock those ports are fixed. vLLM must stay on **8000** and llama.cpp on **8081**. See [Team Flocks](../provider/team-flocks.md).

vLLM and vLLM Metal set **provider_type** to `vllm`. llama.cpp sets it to `llama_cpp`. Change engine with the wizard, not by editing YAML.

## Supported engine versions

vLLM and vLLM Metal need release **0.30.0** or newer. Setup reads the release that is installed. If it is older, setup says **Flockadoo needs vLLM 0.30.0 or newer** and asks to reinstall the current release. `--yes` accepts. If you say no, setup turns **auto_start** off and the client does not serve through that release.

llama.cpp needs build **b13501** or newer, and setup offers to replace an older one the same way. Stop the old llama.cpp first, because it keeps running when the client exits. A llama.cpp you built from a shallow clone (`git clone --depth 1`) reports a very low build number, such as **b1**, whatever release it is, so the client cannot check it and accepts it. Build b13501 or newer.

If you start an older engine yourself, the client prints a warning when it starts, offers no models to Flockadoo, and refuses requests until you upgrade. Stop that engine, then run `flockadoo setup` to install a supported release.

The download runs before the engine starts and shows its progress. A 20 to 60 GB model can take a while. Loading the model can also take a few minutes; setup waits up to **2 hours** for the engine. If it is still not up, check `engine.log` under the [log directory](configuration.md#log-files) and re-run setup or start the client after it is up.

On a Team Flock, that **2 hour** wait is for the engine to load. It is not the peer wait. The owner starts the master first. Once it is up, workers have **60 minutes** to join. If a worker is late, the engines stop. Start the master again, then the workers. See [Team Flocks](../provider/team-flocks.md).

On a Team Flock master or worker, setup leaves **auto_start** off. It downloads the commit the flock serves, then prints the vLLM command and does not start the engine. Every machine in the flock serves the same commit; see [Downloading models](downloading-models.md#team-flocks). A worker with no vLLM binary gets the install without an extra question. If the flock has a **vLLM version** on **Nodes**, setup installs that release. It must be 0.30.0 or newer; setup stops on an older pin. A machine that already has a different release is asked before it is replaced. The wizard also downloads **winglink** and may ask for your password (`winglink needs root to create winglink0`).

## After the wizard

Start the Flockadoo client (not just the LLM engine):

```bash
flockadoo
```

On Windows, use **Start Menu → Flockadoo → Flockadoo Client**. See [Setup: Windows](setup-windows.md).

When `auto_start` is on, later client starts will bring the engine up if `llm_url` is down — they replay the serve flags stored in config and will not spawn a second copy if that port is already in use.

Then set prices on **My Flocks** → **Models**. See [Model pricing](../provider/model-pricing.md).

## Non-interactive setup

For scripts, pass flags instead of answering prompts. `--yes` does **not** install a missing engine unless you also pass `--install`. A worker join installs a missing vLLM even without `--install`.

```bash
flockadoo setup --yes --engine vllm --model Qwen/Qwen2.5-7B-Instruct --api-key "your-provider-api-key"
```

| Flag | Purpose |
| --- | --- |
| `--engine` | `vllm`, `vllm-metal`, or `llama_cpp` |
| `--model` | Catalog alias (must exist for that engine) |
| `--api-key` | Provider API key (or `PROVIDER_API_KEY`) |
| `--yes` | No prompts; requires `--engine`, `--model`, and `--api-key` unless config already has them |
| `--install` | Install the engine if it is missing |
| `--no-start` | Write config only; do not start the engine |
| `--llm-url` | URL of an engine you run yourself. Setup does not install or start an engine, and `auto_start` stays off |
| `--port` | Port for the client's local API (default `8080`) |
| `--url` | Flockadoo API base (catalog + `provider.url`). Wins over `FLOCKADOO_URL` |
| `--offline-catalog` | Local approved-builds JSON instead of the network catalog |
| `--config` | Config path (default `~/.config/flockadoo/config.yaml`) |

With `FLOCKADOO_SKIP_SETUP=1`, the install scripts run this same non-interactive setup for you, with `--llm-url` and the model from `PROVIDER_MODEL` — see [Installation](../getting-started/installation.md#skip-the-wizard-scripts-ci).

## Related

- [Installation](../getting-started/installation.md)
- [Configuration](configuration.md)
- [Model compatibility check](compatibility.md)
- [Setup: Linux](setup-linux.md)
- [Setup: macOS](setup-mac.md)
- [Setup: Windows](setup-windows.md)
