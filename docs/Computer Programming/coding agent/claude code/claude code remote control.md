# Claude Code Remote Control and Mobile Push

Remote Control connects a Claude Code session running on **your machine** to [claude.ai/code](https://claude.ai/code) in a browser or the Claude mobile app (iOS / Android). Claude keeps running locally, so your files, tools and MCP servers stay on your machine. The web page or phone is just another window onto the same session.

Official doc: [code.claude.com/docs/en/remote-control](https://code.claude.com/docs/en/remote-control)

## 1. Requirements

- A claude.ai subscription: Pro, Max, Ultra, Team or Enterprise. **API keys are not supported.**
  - Team / Enterprise: an Owner must first turn on Remote Control in Claude Code admin settings.
- Signed in through claude.ai: run `claude`, then `/login`.
- Talking to `api.anthropic.com` directly. Remote Control doesn't work with Bedrock, Vertex / Agent Platform, Foundry, or an `ANTHROPIC_BASE_URL` gateway or proxy.
- Don't set `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`; either one turns Remote Control off.

## 2. Start Remote Control

There are three ways to start it:

| Way | Command | When to use |
|---|---|---|
| Inside a running session | `/remote-control` (or `/rc`), optionally with a name: `/remote-control My Project` | You're already working and want to continue on your phone |
| New interactive session | `claude --remote-control "My Project"` (or `--rc`) | You want to type in the terminal *and* be reachable remotely |
| Server mode | `claude remote-control --name "My Project"` | Headless: the terminal only waits for remote connections |

The first time, Claude Code asks you to confirm (`Enable Remote Control? (y/n)`); answer `y`.

While connected, the terminal shows an `/rc active` indicator. Run `/remote-control` again to see the URL and QR code, or to disconnect.

## 3. Connect from the web or the phone

- **Browser:** open the URL Claude Code prints. It goes to claude.ai/code.
- **Phone:** scan the QR code. In server mode, press **spacebar** to show or hide it.
- **Or browse to it:** open claude.ai/code, or in the Claude app tap **Code**, then pick the session by name. Online sessions show a computer icon with a green dot.

Don't have the app yet? Run `/mobile` in Claude Code to get a QR code to the app store.

## 4. Auto-connect every session (optional)

Run `/config` and set **Enable Remote Control for all sessions** to `true`, or put this in `~/.claude/settings.json`:

```json
{
  "remoteControlAtStartup": true
}
```

## 5. Push notifications to the mobile app

When Remote Control is on, Claude can push to your phone when a long task finishes or when it needs a decision from you.

1. Install the Claude app (iOS / Android).
2. Sign in with the **same account and organization** you use for Claude Code.
3. Accept the OS notification permission prompt.
4. In the terminal, run `/config` and turn on one or both:
   - **Push when Claude decides**: proactive pushes (task finished, something worth knowing).
   - **Push when actions required**: permission prompts and questions waiting for you.

You can also ask for one in your prompt, e.g. `run the tests and notify me when they finish`.

No pushes are sent while you're typing in or focused on the connected terminal. To also skip them whenever you're at the machine, set `CLAUDE_CLIENT_PRESENCE_FILE` to a marker file path; pushes are skipped while that file exists.

**Not getting notifications?**

- `/config` shows **No mobile registered**: open the Claude app once so it refreshes its push token.
- iOS: check Focus modes and notification summaries under Settings → Notifications → Claude.

## 6. Good to know

- **Security:** your machine only makes outbound HTTPS calls; no inbound ports are opened. The transcript is stored on Anthropic servers to keep devices in sync.
- **Stopping server mode:** `Ctrl+C` stops it. Within about 4 hours, run `claude remote-control` (or `claude remote-control --continue`) in the same folder to bring the sessions back.
- **Bringing back an interactive session:** resume a `--remote-control` or `/remote-control` session with `claude --continue` or `claude --resume`.
- **Turning it off completely:** set `disableRemoteControl` in settings.
