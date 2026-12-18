# Mimiry Skills

Packaged [agent skills](https://skills.sh/) for the [Mimiry](https://mimiry.com) GPU compute platform. Each skill extends your agent with specialized capabilities for launching, managing, and monitoring GPU sessions.

## Install

```bash
npx skills add mimiry-com/mimiry-skills@mimiry
```

## Available Skills

### mimiry

Run GPU (and CPU) compute on Mimiry from your agent, using the [`mimiry` command and SDKs](https://github.com/mimiry-com/mimiry-sdk).

**The skill lets you:**

- Launch a GPU compute session from your agent
- Train a model, run inference, or experiment on a GPU
- Check your Mimiry balance, quota, or session status
- SSH into a running session, or copy files in and out of it
- Manage sessions and volumes: logs, list, status, terminate
- Write scripts and programs against Mimiry with the Python or Go SDK

**Prerequisites:**

- The `mimiry` command, installed with Homebrew (`brew trust mimiry-com/tap && brew install mimiry-com/tap/mimiry`) or Go 1.26+ (`go install github.com/mimiry-com/mimiry-sdk/cmd/mimiry@latest`). The skill checks for it and offers the install that fits your machine.
- For Python code, the SDK: `pip install mimiry` (or `uv add` / `poetry add`) in your project's environment. It carries its own copy of the binary, and is not how to get the terminal command.
- A Mimiry account. No SSH key on it yet? `mimiry ssh register --title "Laptop" --generate ~/.ssh/mimiry` adds one, confirmed in the portal.

Sign in once with `mimiry auth --key <your key>`; `mimiry help` lists every command.

## License

MIT
