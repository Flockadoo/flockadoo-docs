# Joining a flock

You can ask to join someone else’s Team Flock. You do not create that flock, and you do not get your own provider API key for it. You get a **join code** after the owner accepts. Paste that code into setup. Your machine becomes a **worker**.

You need a Flockadoo account with a verified email. Team Flock workers run on **Linux** with an NVIDIA GPU.

## Set how the owner can reach you

The owner sees one contact method on your request. It defaults to your account email.

1. Open **Account Settings**.
2. Stay on **Profile**.
3. Under **How a flock owner can reach you**, add Telegram and Discord if you want.
4. Choose **Preferred contact**. Telegram and Discord stay off until that handle is filled in.
5. Click **Save contact**.

This is not a second login. Flockadoo still emails your account address.

## Ask to join

1. Open the flock link the owner sent you, or go to **Explore** → **Join a flock** and click **Open** on a flock. Flocks are grouped by the model they run.
2. The list is only Team Flocks. It is not **My Flocks** under **Inference** (those are flocks you own or already joined).
3. On the flock page, read the model, OS, engine, GPU on the master, vLLM version, VRAM minimum, open nodes (for example `1 of 2 open`), and the owner’s commission. Every machine uses the OS and engine shown on that page. Matching that GPU is what Flockadoo tests. A different GPU may work, but we have not tested it. See [GPUs across nodes](team-flocks.md#gpus-across-nodes).
4. Click **Request invite**. The list itself has no invite button.

You and the owner each get an email. The email does not include a join code. On the flock page the button changes to **Cancel request**.

**Cancel request** withdraws a pending ask. The owner no longer sees it. You can request again.

You cannot request to join a flock you own.

## After the owner decides

| Result | What you see | Email |
| --- | --- | --- |
| Still waiting | **Cancel request** | “We sent your request…” |
| Accepted | **Show join code** and **Cancel invite** on the flock page | Tells you to open that flock page. The code is not in the email. |
| Rejected | **Request invite** again | The owner declined. |

**Show join code** displays the code **once**. Click **Copy** next to it. A second visit does not show it.

**Cancel invite** withdraws an accepted code that setup has not used yet. You can **Request invite** again.

If you close the page before you copy the code, ask the owner for a **New code**. That replaces the old one. The new code shows once for the owner and once for you under **Show join code**. The old code stops working.

After setup has used the code, this flock shows **In this flock**. To take your machine out, see [Leave a flock](#leave-a-flock).

## Run setup

On the worker machine:

```bash
flockadoo setup
```

When setup asks **Provider API key or join code**, paste the join code (`join-…`). You can paste it with quotes or a label. Setup keeps the `join-` token.

Setup prints **Joining flock** and the model name. It does not ask you to pick an engine or a model. It uses the model the owner saved. If vLLM is missing, setup installs it. It then joins the private network. Enter your password when it prints `winglink needs root to create winglink0`. See [How the machines connect](team-flocks.md#how-the-machines-connect).

If the owner has not saved an intended model, setup stops with `flock … has no model set. Choose one in the dashboard, then re-run setup`.

The code is spent when this machine enrolls, not when the engine is healthy. Setup saves that result on this machine. Running setup again prints `This machine is already in the flock. To leave it: flockadoo flock leave` and does not ask for a code.

You need a new code when:

- Setup never finished saving.
- The owner removed this machine. The client says `the owner removed this machine from the flock. Re-run setup and paste a new join code`.
- Setup says `one-shot key was rejected` or `the one-shot key was already used`.

For those last two, pass the new code yourself. A plain re-run will not ask:

```bash
flockadoo setup --api-key "join-…"
```

Ask the owner for **New code** first. The old code stops working.

## Start when the owner says

Setup does not start the engine. It prints the command for your machine and saves it. The command uses the full path to the engine, so you do not have to activate a virtual environment first. To see it again, run `flockadoo` on that machine.

Do not run that command until the owner says the master is up. You have **60 minutes** from then to join. If you are late, the engines stop and the owner starts the master again.

On a Team Flock, vLLM must listen on **8000** and llama.cpp must listen on **8081**. Do not change `--port`. The other machines in the flock find the engine on those ports. An engine on a different port stays on this machine. The flock network also opens a few other ports between the machines. Keep the port the printed command already has. See [Team Flock networking](Team Flock-networking.md).

If vLLM stops with "less than desired GPU memory utilization", lower `--gpu-memory-utilization` in the command. See [the FAQ](../provider-client/faq.md#free-memory-on-device-cuda0-is-less-than-desired-gpu-memory-utilization).

After the command is running, start the client:

```bash
flockadoo
```

If the engine is not running, the client prints the command again. It does not start the engine for you.

Your engine starting does not mean the flock is live. The owner waits until vLLM on the master prints `Application startup complete.`, `/v1/models` lists a model, and the next health sync lands. See [Wait for the flock to come live](team-flocks.md#wait-for-the-flock-to-come-live).

The long wait you may see during setup (up to **2 hours**) is the model download. It is not the 60 minute start window.

## Leave a flock

You can take your machine out of a flock at any time. You do not need the owner.

1. Stop the client (`Ctrl-C`, or stop its service).
2. On the worker machine, run:

    ```bash
    flockadoo flock leave
    ```

    Enter your password when sudo asks. Winglink needs root to stop.

The command:

- tells Flockadoo this machine has left. The flock's **Nodes** page no longer lists it, and it stops earning from that flock.
- removes the flock's settings from `~/.config/flockadoo/config.yaml`: the node token, the flock role, the engine command and model commit the flock set, and the spent join code.
- logs this machine out of the private network and stops `winglinkd`.

It then prints:

```text
This machine has left the flock.
If the flock's vLLM is still running here, stop it: pkill -f 'vllm serve'
To serve on your own, run: flockadoo setup --api-key <your provider API key>
```

Stop the flock's vLLM on this machine if it is still running. It uses the GPU and is no use outside the flock.

If Winglink does not stop, the command prints `Winglink did not stop` and the two commands to run yourself. You have still left the flock.

If Flockadoo cannot be reached, nothing changes on your machine. Run the command again later. If the owner already removed you, the command still cleans up your machine.

To serve on your own afterwards, run setup with your own provider API key:

```bash
flockadoo setup --api-key "<your provider API key>"
```

To join again later, [ask to join](#ask-to-join) and paste the new join code into setup.

`flockadoo flock leave` is for workers. On the master it refuses. To stop a flock you own, [delete it](deleting-flocks.md). The owner can also remove a worker with **Remove** on **Nodes**. See [Inviting nodes](inviting-nodes.md).

## Related

- [Team Flocks](team-flocks.md)
- [Team Flock networking](Team Flock-networking.md)
- [Inviting nodes](inviting-nodes.md)
- [Flock earnings](flock-earnings.md)
- [Setup wizard](../provider-client/setup.md)
