---
name: mimiry
description: >
  Run GPU (and CPU) compute on Mimiry with the `mimiry` command and the Mimiry
  SDKs. Use this skill whenever the user wants to run a GPU job, start a compute
  session, train a model, run inference, launch a container on a GPU, check
  their balance or quota, manage running sessions or volumes, SSH into a
  session, copy files in or out of one, or write a script, pipeline or program
  (Python or Go) that uses Mimiry. Also triggers when the user mentions Mimiry,
  Mimiry compute, GPU sessions, or asks to "run this on a GPU" or "launch a
  training job". Covers quick one-liners, interactive job building, and
  automation.
---

# Mimiry — GPU compute

Everything goes through **`mimiry`**, the Mimiry command, or the SDK built on the
same library (Python `mimiry`, Go `github.com/mimiry-com/mimiry-sdk/mimiry`).

> 🚨 **Three rules that hold for every step below**
>
> 1. **Never call the HTTP API with `curl`, and never implement sign-in yourself.**
>    `mimiry` signs in with the user's SSH key, caches and renews the token, and
>    reports errors. Anything it does, do with it; for code, use the SDK.
> 2. **Never hard-code or guess a host.** The host is `platform` unless the user
>    names another one; then pass it as `--host <host>` (or `MIMIRY_HOST`). Do not
>    invent hostnames or URLs.
> 3. **Never ask the user for a confirmation code, a token or a private key.**
>    Whoever has the confirmation code that `mimiry ssh register` asks for can
>    add their own key to the user's account. The user types it into their own
>    terminal, and nowhere else.

The skill covers:

1. **Setup**: install `mimiry`, register an SSH key, sign in
2. **Operations**: availability, balance, sessions, logs, SSH, files, volumes
3. **Job building**: gather what the user wants, then start and watch the session
4. **Automation**: the Python and Go SDKs, and running Python functions remotely

---

## Part 1: Setup

Setup is two steps, each done the same way: **check** first, **ask** only when
the check says something is missing, **guide** the user through it, then
**verify**. A user who is already set up is asked nothing.

### Step 1: the `mimiry` command

**Check:**

```bash
mimiry --version && command -v mimiry
```

If both succeed, look at the path `command -v` printed. If it is inside a
Python environment (a `venv`, `.venv`, conda or `site-packages` directory, or
`$VIRTUAL_ENV`), the `mimiry` on the PATH came from `pip` and is only there
while that environment is active. Say so once, in a sentence: a Homebrew or Go
install would be the same in every terminal. Then carry on; do not reinstall
anything. Both copies share the sign-in state in `~/.mimiry/`, and the
platform asks an outdated copy to update.

**Ask:** if `mimiry` is not found, tell the user it is needed and suggest the
**one** install that fits their machine. Run it only after they agree:

| The machine has | Suggest |
|---|---|
| `brew` (`command -v brew`) | `brew trust mimiry-com/tap && brew install mimiry-com/tap/mimiry` |
| `go` 1.26 or later (`go version`), and no `brew` | `go install github.com/mimiry-com/mimiry-sdk/cmd/mimiry@latest` |
| neither | Tell the user that either Homebrew or Go is needed, and let them choose and install it. Do not install a package manager or a toolchain yourself. |

**The terminal command is installed with Homebrew or Go, never with `pip`.**
`pip install mimiry` installs the Python SDK into whichever Python environment
is active, so the `mimiry` command it adds belongs to that environment alone.
`pip` is for Python projects, in that project's own environment (Part 5).

Homebrew also sets up tab completion and upgrades with `brew upgrade`. After
`go install`, the binary is in `$(go env GOPATH)/bin`, which must be on the
user's PATH; if `mimiry` is still not found, tell them that. Windows is not
supported yet.

**Verify:** `mimiry --version` again.

`mimiry` needs nothing else: no `curl`, `jq`, `openssl` or `ssh-keygen`. Only
`mimiry session ssh` uses the user's OpenSSH client.

### Step 2: signing in

**Check:**

```bash
mimiry auth
```

With no flags it signs in with the key it remembers and prints
`Signed in to <host> as <account>`. If it does, setup is done: say who the user
is signed in as and move on. If it fails, read the message. "Name the host"
means this machine has signed in to a host other than `platform` before, so
none is chosen for it: ask the user which host they mean (normally
`platform`), and pass it as `--host` on this and every later command.
Otherwise, ask.

**Ask:**

> Do you have an SSH key registered on your Mimiry account? If so, where is it?

**Guide, when they have one.** Sign in with the key path they give (the
private key, or its `.pub` when the key is held by `ssh-agent`):

```bash
mimiry auth --key <key_path>
```

`mimiry` remembers the key for that host, so **later commands need no `--key`**.
Sign-in state is kept in `~/.mimiry/`, which is shared between shells and
processes, so nothing has to be sourced or exported between commands. If the
key is refused as not registered, continue as below with that key.

**Guide, when they do not have one.** The user registers a key from their own
terminal. It is interactive (it waits for a code typed at the terminal), so
**the user runs it**, not you. In Claude Code they can type it with a leading
`!`:

```bash
mimiry ssh register --title "<machine name>" --generate ~/.ssh/mimiry   # a new Ed25519 key
mimiry --key <existing_key> ssh register --title "<machine name>"       # or a key they already have
```

It prints a link. The user opens it, signs in to the portal and approves with
their two-factor code (or a code sent by email). The page then shows a
confirmation code, which the user types into the terminal where the command is
waiting. Once the key is added, `mimiry` signs in with it and remembers it. If
`mimiry` says the platform asks it to update, upgrade it the way it was
installed (`brew upgrade mimiry`, or the same `go install`), then run the
command again.

**Verify:** run `mimiry auth` again and tell the user which account they are
signed in as. A key added to the wrong account shows up here.

One key does two jobs: it signs in to Mimiry and it lets the user into their
sessions over SSH.

### Output for you vs output for the user

- Add **`--json`** when you need to read a result. It prints the API's JSON
  instead of a table.
- Show the user the **table form** (no `--json`); it is written for people.
- A failed command **exits non-zero** and says why on stderr. Read the message
  and act on it rather than retrying blindly.
- `mimiry <command> --help` describes any command, and `mimiry help` lists them.
  Check `--help` before using a flag that is not in this document.

---

## Part 2: Operations

| What | Command |
|---|---|
| GPU models in stock, with prices (needs no key) | `mimiry availability` |
| Your balance | `mimiry balance` |
| Your usage limits | `mimiry quota` |
| Credits and debits, newest first | `mimiry transactions` (`--resource <id>` for one session or volume) |
| List sessions | `mimiry session list` (`--state running`, `--state-not terminated`) |
| One session | `mimiry session status <id>` |
| Container output | `mimiry session logs <id>` (`--tail 500`, `--since 30m`) |
| Wait until ready or finished | `mimiry session wait <id>` |
| A shell over SSH | `mimiry session ssh <id>` |
| Run one command and get its exit status | `mimiry session exec <id> -- nvidia-smi` |
| Copy a file in | `mimiry session upload <id> <local file> <path in the session>` |
| Copy a file out | `mimiry session download <id> <path in the session> <local file>` |
| End a session | `mimiry session terminate <id>` |
| Volumes | `mimiry volume create / list / status / extend / delete / wait` |
| Add an SSH key to the account | `mimiry ssh register` (the user runs it, see Part 1) |

### Availability

```bash
mimiry availability                          # what is in stock now
mimiry availability --family H100,A100       # narrow by GPU family
mimiry availability --min-vram 40 --max-rate 3   # at least 40 GB, at most 3 EUR/h
mimiry availability --location FI-1          # one location
mimiry availability --all                    # include models with no stock
mimiry availability --max-gpus 0             # CPU machines (no GPU)
```

The table's `MODEL` column holds the names that `session create --gpu` takes
(for example `A100_80G_SXM`). `FAMILY` values (for example `A100`) go to
`--family`. With `--json` the result is a list of models, each with `name`,
`family`, `vram_gb`, `available`, and `skus[]` (GPU count, vCPUs, memory,
`from_hourly_rate`, locations).

Prices change; **always read them from `mimiry availability`** and never quote a
price from memory. Prices are in EUR per hour.

### Logs

`mimiry session logs <id>` prints what the container wrote. While the machine
is still starting there are no container logs yet; `mimiry session status <id>`
shows how far it has got.

### SSH, ports and files

```bash
mimiry session ssh <id>                               # a shell in the container
mimiry session ssh <id> -- -L 8888:localhost:8888     # forward a port (e.g. Jupyter)
mimiry session ssh <id> -- nvidia-smi                 # one command instead of a shell
```

`session ssh` goes through the Mimiry gateway and checks the session's published
host key, so nothing is trusted on first use. Do not print bare `ssh -i … <host>`
commands with `StrictHostKeyChecking=no`; use `mimiry session ssh`.

For `scp`, `rsync` or the user's own `ssh`, `mimiry session proxy <id>` is the
same connection as an SSH `ProxyCommand`; `mimiry session proxy --help` shows the
`~/.ssh/config` lines. For single files, `session upload` / `session download`
are simpler.

---

## Part 3: Job building

When the user wants to run something new, gather what you need **in plain
conversation**. Do not use fixed option menus. Users often answer several
questions at once, or ask something back. Use what they already said.

### What to gather

1. **Set up?** Run Part 1's checks (`mimiry --version`, then `mimiry auth`);
   ask only about what they show is missing.
2. **Image**: what container to run. If they are unsure, suggest one:
   - PyTorch: `nvcr.io/nvidia/pytorch:24.01-py3`
   - TensorFlow: `nvcr.io/nvidia/tensorflow:24.01-tf2-py3`
   - Plain CUDA: `nvcr.io/nvidia/cuda:12.3.1-devel-ubuntu22.04`
   - Or any public image URI
3. **Machine**: run `mimiry availability`. Default to the cheapest model in
   stock that fits the job unless the user asks for more. Ask about VRAM if the
   job is a large model.
4. **What to run**: a command (a batch job), or nothing (interactive, over SSH)?
5. **Session name**: suggest one from the task (letters, digits, `-` and `_`).

Only when relevant: environment variables (`--env NAME=VALUE`), a volume
(`--volume NAME:PATH`), a location (`--location`), a price ceiling
(`--max-rate`), a time limit (`--max-duration 4h`).

Before creating, check the money: `mimiry balance` (and `mimiry quota` if they
run many sessions).

### Creating the session

```bash
# A batch job: runs the command, ends when it finishes
mimiry session create nvcr.io/nvidia/pytorch:24.01-py3 \
    --name mnist --gpu <MODEL> \
    --command "python train.py --epochs 3" \
    --wait

# Interactive: no command, kept alive until the user terminates it
mimiry session create nvcr.io/nvidia/cuda:12.3.1-devel-ubuntu22.04 \
    --name cuda-dev --family <FAMILY> \
    --auto-terminate never \
    --wait
```

Add `--json` when you need the session ID or state from the result.

| Flag | Use |
|---|---|
| `<image>` (argument) | The container image URI |
| `--name` | Required |
| `--gpu A,B` | Exact models, in order of preference (`MODEL` from `availability`) |
| `--family A100,H100` / `--vram 40,80` | Any model in these families / with this much GPU memory |
| `--command "…"` | The command to run; omit for an interactive session |
| `--auto-terminate` | `on_complete` (default: end when the command finishes), `on_success` (end only if it exits 0), `never` (interactive) |
| `--env NAME=VALUE` | Environment variable (repeatable) |
| `--volume NAME:PATH` | Mount an existing volume (repeatable) |
| `--location FI-1` | Run in that location (see `availability`) |
| `--max-rate 2.5` | Refuse machines above this price, EUR per hour |
| `--max-duration 6h` | End the session after this long |
| `--max-gpus 0 --min-vcpus 16 …` | A CPU machine (no GPU) |
| `--wait` (`--timeout 30m`) | Wait until ready, then show the session |

At least one machine selector is needed: `--gpu`, `--family`, `--vram`,
`--max-gpus`, `--cpu-gen`, or a vCPU, memory or price bound.

By default the key the user signed in with is the one that may SSH into the
session. `--ssh-public-key <file>` or `--ssh-key-id <id>` pick another;
`--no-ssh` turns SSH off.

`--wait` (and `mimiry session wait <id>`) returns when the session is running
and reachable over SSH, or has finished. It **fails** (non-zero exit) if the
machine could not be provisioned, the image could not be pulled or started, or
the command exited non-zero. When it fails, show the user
`mimiry session status <id>` and `mimiry session logs <id>`.

### Session lifecycle

A session has a **`state`** (what it is) and an **`operation`** (what is
happening right now, empty when resting):

```
submitted → provisioned → booting → setting_up → pulling_image → running → exited → idle | terminating → terminated
```

| State | Meaning |
|---|---|
| `running` | The container is up |
| `exited` / `idle` | The command finished; the machine is still there |
| `terminating` → `terminated` | Ending / ended. Billing stops at `terminated` |
| `provision_failed` | No machine could be provided |
| `pull_failed` / `start_failed` | The image could not be pulled / started. Fatal for the job, but the machine is still there and still billed until it is terminated |
| `boot_failed` / `setup_failed` | A step reported an error and the session carries on, degraded |

`operation` looks like `provisioning`, `starting__pulling_image`, or
`terminating`. Filters such as `--state` take states.

**Billing runs from provisioning until the session is terminated.** If a job
fails or finishes and the session was not set to end on its own, terminate it,
or tell the user to.

### After the session is running

Give the user commands they can paste into their own terminal, with the **real
session ID** filled in. Never print shell variables, tokens or placeholders:

```
mimiry session status 7f3c…        # where it is
mimiry session logs 7f3c…          # what the container printed
mimiry session ssh 7f3c…           # a shell inside it
mimiry session terminate 7f3c…     # end it (billing stops)
```

If the user signed in with a non-default host, add the same `--host` to each
line. For an interactive session, remind them it keeps billing until it is
terminated.

To run work in a session yourself, prefer `session exec` and `session upload` /
`session download` over an interactive shell:

```bash
mimiry session upload <id> train.py /workspace/train.py
mimiry session exec <id> -- python3 /workspace/train.py --epochs 3
mimiry session download <id> /workspace/model.pt ./model.pt
```

`session exec` passes each argument as it is, with no shell; for pipes or
globs, run one: `mimiry session exec <id> -- sh -c 'nvidia-smi | head -5'`.

---

## Part 4: Volumes

Persistent block storage that outlives sessions. Create it once, mount it on
any session in the same location, one session at a time.

```bash
mimiry volume create --name data --size 100 --wait            # 100 GB, nvme by default
mimiry volume create --name data --size 500 --location FI-1 --wait
mimiry volume list
mimiry volume status <id>
mimiry volume extend <id> --size 200                          # grow only
mimiry volume delete <id>                                     # detaches first if needed
```

Mount at session creation:

```bash
mimiry session create nvcr.io/nvidia/pytorch:24.01-py3 \
    --name train --gpu <MODEL> --volume data:/mnt/data --wait
```

Create the volume in the location the sessions will run in. A volume
**belongs to an organisation**; a session that mounts one belongs to the same
organisation. When the user is in more than one, pass `--org <id>` to both
`volume create` and `session create`. When a session ends, its volumes are
detached and ready for the next one. A volume has the states `submitted`,
`provisioned`, `failed` and `deleted`; being attached is not a state.

---

## Part 5: Automation and code

When the user asks for a script, a pipeline, CI or a program, use the SDK, not
the CLI parsed with `grep`. Both SDKs resolve the host, key and token exactly as
`mimiry` does, and share its sign-in state.

### Python

**Code that talks to Mimiry from Python uses the SDK.** Install it into the
project's own environment: its venv, or its uv or Poetry project (Python 3.11
or later). Ask before installing if it is not already a dependency, and add it
to the project's dependency file when there is one:

```bash
pip install mimiry          # inside the project's activated venv
uv add mimiry               # a uv project
poetry add mimiry           # a Poetry project
```

The SDK carries its own copy of the `mimiry` binary and always calls that one,
never whatever `mimiry` is on the PATH. So it needs no separate CLI install, and
it does not replace one: the terminal command is still the Homebrew or Go
install from Part 1. Never `pip install mimiry` outside a project environment
to get the terminal command.

```python
import mimiry

c = mimiry.Client()          # host "platform" and the key `mimiry auth` saved
# or: mimiry.Client(host="platform", key="~/.ssh/mimiry")

s = c.sessions.create(
    name="mnist",
    image={"uri": "nvcr.io/nvidia/pytorch:24.01-py3"},
    gpu={"types": ["<MODEL>"]},
    command="python train.py --epochs 3",
    auto_terminate={"mode": "on_complete"},
)
try:
    s = c.sessions.wait_ready(s.id, timeout=1800)
except mimiry.SessionFailedError as e:
    print("failed:", e)
print(c.sessions.logs(s.id, tail=100).logs)
```

The keyword arguments of `sessions.create` are the API's create-session body
(`name`, `image`, `gpu`, `command`, `environment_vars`, `volume_mounts`,
`auto_terminate`, `max_duration`, …). Other services: `c.sessions` (`list`,
`get`, `logs`, `exec`, `upload`, `download`, `terminate`), `c.volumes`,
`c.gpus.availability(...)`, `c.account` (`balance`, `quota`, `transactions`).
Errors are subclasses of `mimiry.MimiryError` (`APIError`,
`SessionFailedError`, `TimeoutError`, …).

**Running Python functions on a GPU.** `pip install mimiry` also installs
`mimiry_serverless`, which runs a decorated function in a session and returns
its result:

```python
from mimiry_serverless import function, Image

@function(family="A100", image=Image.python().pip_install("torch"))
def matmul(n: int) -> float:
    import torch
    a = torch.rand(n, n, device="cuda")
    return float((a @ a).sum())

print(matmul.remote(4096))
```

With no machine selector it uses the cheapest GPU. `.map()` runs it over many
inputs.

### Go

```bash
go get github.com/mimiry-com/mimiry-sdk/mimiry@latest
```

```go
o, err := mimiry.ResolveOptions("", "") // the host and key every Mimiry tool would use
if err != nil {
	return err
}
c, err := mimiry.New(o)
```

`c.Sessions()`, `c.Volumes()`, `c.Account()` and `c.SSHKeys()` mirror the CLI;
`Sessions().WaitReady` returns `*mimiry.SessionFailedError` on failure. See the
package documentation for the exact types.

### Shell scripts

A shell script can use `mimiry … --json` with `jq`, and check exit statuses:

```bash
set -euo pipefail
id=$(mimiry session create "$IMAGE" --name "$NAME" --gpu "$GPU" \
       --command "$CMD" --json | jq -r .id)
mimiry session wait "$id" || { mimiry session logs "$id"; exit 1; }
```

---

## When something goes wrong

`mimiry` prints the reason. Common ones:

| Message is about | What to do |
|---|---|
| No key / not signed in | Part 1, Step 2: check with `mimiry auth`, then ask |
| Key not registered | The user registers it with `mimiry ssh register` |
| Insufficient balance | The account needs credit; show `mimiry balance` |
| Quota exceeded | Show `mimiry quota`; end sessions that are no longer needed |
| Nothing matches / no capacity | Widen the request (`--family`, a higher `--max-rate`, another location); check `mimiry availability` |
| Session not running (logs, SSH) | `mimiry session status <id>`; wait with `mimiry session wait <id>` |
| The platform asks the client to update | Upgrade the way it was installed: `brew upgrade mimiry`, or the same `go install`; in a Python project, `pip install -U mimiry` (or `uv`/`poetry`) in that project's environment |
| A machine already signed in to another host | Pass `--host` with the host the user means |

## Tips

- Check availability and balance before creating a session.
- Default to the cheapest model in stock that fits, unless the user wants more.
- Batch jobs end on their own (`on_complete`). Interactive sessions do not:
  remind the user to terminate them.
- Never name or guess where machines come from. Mimiry chooses the machine;
  locations are codes such as `FI-1`, read from `mimiry availability`.
