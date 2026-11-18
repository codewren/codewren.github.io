# Paseo Tutorial: Run Claude Code and OpenCode on a Linux Server (SSH only), Monitor from Phone and Browser

web: https://paseo.sh/ · docs: https://paseo.sh/docs · github: https://github.com/getpaseo/paseo

## 1. The use case

- I have a Linux server and I can **only reach it with SSH**.
- **Claude Code and OpenCode are already installed and logged in** on it.
- I want to start, steer and stop these agents from the SSH terminal, keep them running after I log out, and **watch and approve them from my phone or laptop browser**.

---

## 2. How Paseo runs your agent (read this first)

### 2.1 Paseo only sees agents that Paseo starts

```
   SSH terminal ── paseo run / ls / attach / send / stop ──┐
                                                           ▼
                         ┌────────── Linux server ──────────┐
                         │ paseo daemon (background service)│
                         │   ├── Claude Code agent          │
                         │   └── OpenCode agent             │
                         └────────────────┬─────────────────┘
                                          │ encrypted relay (outbound only)
                                ┌─────────┴─────────┐
                             Phone app       Laptop browser
```

| You type | Does Paseo monitor it? |
|---|---|
| `claude` or `opencode` directly in SSH | **No.** Paseo doesn't know about it. |
| `paseo run --provider claude "..."` | **Yes.** It shows up in `paseo ls`, the phone and the browser. |

The agent belongs to the Paseo daemon, not to your SSH session, so **it keeps running after you log out**.

### 2.2 Do I see the normal Claude Code interactive screen? **No.**

When Paseo starts Claude Code, it drives it **headless** through Anthropic's Claude Agent SDK (the same engine as Claude Code, controlled by a program instead of a person typing). OpenCode is also driven by Paseo rather than shown in its own screen. That means:

- the full-screen `claude` / `opencode` interface does **not** appear in your terminal
- you see the agent through **Paseo's views** instead:

| Where | What you see |
|---|---|
| Phone / browser | A chat-style view: messages, tool calls, file diffs, permission buttons |
| SSH: `paseo attach <id>` | Live text stream of the agent's output (read-only; Ctrl+C detaches and **does not stop** the agent) |
| SSH: `paseo logs <id>` | The agent's full timeline |
| SSH: `paseo send <id> "..."` | Your way to "type" to the agent |

So on the CLI, the conversation is: **`paseo run`** (first message) → **`paseo attach` / `logs`** (read) → **`paseo send`** (reply) → repeat.

If you really want the native interactive screen, see [section 7](#7-i-want-the-real-interactive-claude-screen). It comes with trade-offs.

### 2.3 Why do I have to give a prompt when I start it?

`paseo run` is built as "start an agent **with a task**". The prompt is a required argument, and the CLI refuses to start without one ("A prompt is required"). There is no interactive `paseo run` that opens an empty chat. In the `claude` interface, the first thing you type is the first message; in Paseo, the prompt **is** that first message.

You don't need a big upfront plan. Start small and continue the conversation with `paseo send`:

```bash
paseo run --provider claude --no-wait "Read this repo and tell me how it's structured. Don't change anything yet."
paseo send <id> "OK, now add input validation to the signup form"
paseo send <id> "Also add tests for it"
```

---

## 3. One-time setup (all in your SSH session)

### Step 1 — Check that your agents are detectable

Paseo finds agents through `PATH`, so check that the binaries are there:

```bash
which -a claude opencode     # each must print a path
type -a claude               # if it says "alias" or "function", Paseo can't use it: it needs the real binary
```

### Step 2 — Install Paseo

```bash
npm install -g @getpaseo/cli
paseo --version
```

### Step 3 — Set a password

```bash
paseo daemon set-password
```

Your phone and browser will ask for it.

### Step 4 — Start the daemon

```bash
paseo daemon start      # background service; returns your prompt and prints address + PID
paseo daemon status     # confirm it's running
```

### Step 5 — Ask the daemon whether it can see your agents

This is the real check, because it uses the daemon's own environment, not your shell's:

```bash
paseo provider diagnostic claude
paseo provider diagnostic opencode
```

The output shows the command Paseo will use, the daemon's `PATH`, the binary it found, its version and the provider status.

**If it says `not found`**, the binary's directory isn't on the daemon's `PATH`. This often happens when the CLI was installed with nvm, asdf or mise. Pin the path in `~/.paseo/config.json`:

```json
{
  "agents": {
    "providers": {
      "claude":   { "command": ["/home/me/.local/bin/claude"] },
      "opencode": { "command": ["/home/me/.npm-global/bin/opencode"] }
    }
  }
}
```

Use the paths from `which -a`, then run `paseo daemon reload` (or `paseo daemon restart`) and run the diagnostic again.

Setup is done. Config is in `~/.paseo/config.json` and the log is in `~/.paseo/daemon.log`.

---

## 4. Daily use from SSH: start, watch, talk, stop

### Start

The agent works in the directory you run the command from.

```bash
cd ~/dev/my-app
paseo run --provider claude   --no-wait "Fix the failing test in tests/test_auth.py"
paseo run --provider opencode --no-wait "Write docstrings for src/utils.py"
```

- `--no-wait` gives your prompt back right away. Without it, `paseo run` blocks until the agent finishes its task.
- To pick a model, use `--provider claude/<model>`, e.g. `claude/opus-4.6`.

> **Two agents on the same repo?** Give one its own git worktree so they don't edit the same files:
> ```bash
> paseo run --provider opencode --no-wait \
>   --new-workspace worktree --worktree-mode branch-off \
>   --new-branch feature/docs --base origin/main \
>   "Write docstrings for src/utils.py"
> ```

### See what's running

```bash
paseo ls        # agents + IDs (short IDs work: "abc" for "abc123")
paseo ls -g     # across all workspaces/projects
```

### Watch

```bash
paseo attach <id>           # live stream; Ctrl+C = stop watching (agent keeps running)
paseo logs <id> --tail 30   # recent history
paseo logs <id> -f          # follow
```

### Approve what it's waiting for

Agents pause when they need permission to run a command or edit files.

```bash
paseo permit ls             # pending requests
paseo permit allow --all    # approve all
paseo permit deny --all     # reject all
```

### Talk to it

```bash
paseo send <id> "use pytest fixtures instead"            # by default this interrupts the current turn
paseo send <id> --behavior steer "also check edge cases"  # nudge it without interrupting
```

### Stop

```bash
paseo stop <id>             # stop this agent
```

### Log out

Just close SSH; agents keep running. Next time, run `paseo ls`.

### Stop or start Paseo itself

```bash
paseo daemon stop
paseo daemon start
```

### Cheat card

| Goal | Command |
|---|---|
| Is my agent detectable? | `paseo provider diagnostic claude` |
| Start Claude Code | `paseo run --provider claude --no-wait "..."` |
| Start OpenCode | `paseo run --provider opencode --no-wait "..."` |
| List | `paseo ls` |
| Watch live | `paseo attach <id>` |
| Approve | `paseo permit allow --all` |
| Reply | `paseo send <id> "..."` |
| Stop agent | `paseo stop <id>` |

---

## 5. Monitor from your phone

### Step 1 — Get the pairing QR code from your SSH session

```bash
paseo daemon pair
```

Answer **yes** to "Enable relay to pair a device?" (or run `paseo daemon pair --relay` to skip the question). The terminal prints a **QR code** and a link like `https://app.paseo.sh/#offer=...`.

> **What `paseo daemon pair` does — confirmed from the Paseo CLI docs and source:**
>
> - It connects to the **daemon that is already running** on this server (the one from `paseo daemon start`), and prints the QR code and link **for that daemon**.
> - It **never starts a new daemon** and doesn't restart the existing one.
> - Turning the relay on is applied to the running daemon **live**, with no restart needed. Your running agents aren't affected.
> - If the daemon is **stopped**, it prints an *"Offline pairing offer"* and tells you to run `paseo daemon start`. Pairing only works once that daemon is running.
> - The daemon's identity is a key pair saved in `~/.paseo/daemon-keypair.json`, so it stays the same daemon across restarts. Run `paseo daemon pair` again any time to show the QR code or link again.

### Step 2 — Pair the phone

1. Install the **Paseo** app (App Store / Google Play).
2. Scan the QR code shown in your SSH terminal. If it doesn't scan well, choose **Paste pairing link** and paste the `https://app.paseo.sh/#offer=...` link.
3. Enter your password.

The connection goes server → relay → phone, **end-to-end encrypted**. The server only makes an outbound connection, so no ports are opened and no VPN is needed.

### What you get on the phone

- Every agent started with `paseo run`, with its state
- The live conversation: messages, tool calls, diffs
- **Approve / Deny** buttons for permission requests
- A message box to reply (same as `paseo send`) or start a new agent

> Keep the QR code and link private. Together with your password, they are the key to your server.

---

## 6. Monitor from a browser, or a CLI on another machine

You use the **same link** from `paseo daemon pair` in both cases.

### Browser on your laptop

Paste the `https://app.paseo.sh/#offer=...` link into the laptop browser and enter your password. It opens Paseo's web app connected through the same encrypted relay, with the same views as the phone.

> The docs describe this link as "the same link the mobile app uses for QR pairing", but they don't show a step-by-step browser flow. If the browser doesn't connect, the phone app and the CLI below are fully documented.

### Paseo CLI on another machine (laptop, another server)

With `paseo` installed there, you can control the server's daemon through the relay. No SSH and no open ports are needed:

```bash
export PASEO_HOST='https://app.paseo.sh/#offer=eyJ2Ijo...'
paseo ls
paseo attach <id>
paseo run --provider claude "fix the failing tests"
```

---

## 7. "I want the real interactive Claude screen"

A Paseo agent (sections 4–6) never shows the native interface. If you need it, there are two options:

### Option A — Run `claude` inside a Paseo terminal

Paseo workspaces can hold real terminals, and the phone and browser apps display them as live terminals:

```bash
cd ~/dev/my-app
paseo terminal create --name claude-tui            # prints the terminal id
paseo terminal send-keys <terminal-id> -l "claude"
paseo terminal send-keys <terminal-id> Enter
```

Then open that terminal tab in the phone or browser app to see and type into the normal Claude Code screen. From SSH you can only snapshot it with `paseo terminal capture <terminal-id>`.

Trade-off: this is just a terminal, **not a Paseo agent**. It won't appear in `paseo ls`, and permission prompts appear inside the Claude screen, not as Approve/Deny buttons.

### Option B — Work in `claude` normally, then hand the session to Paseo

Paseo can import an existing provider session as a Paseo agent:

```bash
# 1. exit claude first (don't keep two programs on one session)
# 2. find the session ID: it's shown by `claude --resume`, and is the .jsonl filename under ~/.claude/projects/<project-dir>/
paseo agent import <session-id> --provider claude --cwd ~/dev/my-app
```

From then on it's a normal Paseo agent with the same history: `paseo ls`, `send`, the phone and the browser all work.

---

## 8. Keep the daemon running after a reboot (optional)

`paseo daemon start` does not come back after a reboot. One way to fix that is a systemd user service. This is a standard systemd pattern, not something from the Paseo docs.

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/paseo.service <<'UNIT'
[Unit]
Description=Paseo daemon
After=network-online.target

[Service]
# PATH must contain paseo, claude, opencode, git (check with: which -a paseo claude opencode)
Environment=PATH=%h/.local/bin:%h/.npm-global/bin:/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/bin/env paseo daemon run
Restart=on-failure

[Install]
WantedBy=default.target
UNIT

paseo daemon stop
systemctl --user daemon-reload
systemctl --user enable --now paseo
sudo loginctl enable-linger $USER
paseo daemon status
```

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| `paseo ls` is empty, but `claude` is running | That `claude` wasn't started by Paseo. Use `paseo run`, or import it (section 7B). |
| `provider diagnostic` says not found | Pin the binary path in `~/.paseo/config.json` (section 3, Step 5). |
| Agent seems stuck | It's probably waiting for approval: `paseo permit ls`. |
| `paseo daemon pair` → `RELAY_DISABLED` | Use `paseo daemon pair --relay`. |
| `paseo daemon pair` says "Offline pairing offer" | The daemon isn't running: `paseo daemon start`. |
| Claude auth error in an agent | Log in again with `claude` in SSH, then start a **new** agent. Running agents keep their old login. |
| Anything else | `tail -f ~/.paseo/daemon.log` |
