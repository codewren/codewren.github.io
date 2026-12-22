# Zellij Quick Sheet

**Use case:** a terminal multiplexer (tmux alternative) for SSH work on a Linux server: keep sessions alive after disconnect, split panes, open tabs. Its status bar shows the available keys, so there is less to memorize.

Home page: [zellij.dev](https://zellij.dev/)

## 1. Setup

```bash
# Install the prebuilt binary (x86_64 Linux) into ~/.local/bin
mkdir -p ~/.local/bin
curl -L https://github.com/zellij-org/zellij/releases/latest/download/zellij-x86_64-unknown-linux-musl.tar.gz \
  | tar -xz -C ~/.local/bin
zellij --version

# Write the default config to edit later
mkdir -p ~/.config/zellij
zellij setup --dump-config > ~/.config/zellij/config.kdl
zellij setup --check            # show config/layout paths and check for problems
# (setup has no short alias; --dump-config and --check have no short flags)
```

## 2. Sessions (CLI)

| Task | Full command | Short form |
| :--- | :--- | :--- |
| Start a new session | `zellij` | `zellij` |
| Start a named session | `zellij --session work` | `zellij -s work` |
| Attach, or create it if missing | `zellij attach --create work` | `zellij a -c work` |
| List sessions | `zellij list-sessions` | `zellij ls` |
| Attach to a session | `zellij attach work` | `zellij a work` |
| Attach to (resurrect) an exited session | `zellij attach work --force-run-commands` | `zellij a work -f` |
| Kill a session | `zellij kill-session work` | `zellij k work` |
| Kill all sessions | `zellij kill-all-sessions --yes` | `zellij ka -y` |
| Delete a dead (exited) session | `zellij delete-session work` | `zellij d work` |
| Start with a layout | `zellij --layout compact` | `zellij -l compact` |

Tip: add `zellij attach -c main` (short: `zellij a -c main`) to your SSH login so you always land in the same session.

## 3. Keybindings (default)

Zellij uses **modes**. Press the mode key, then the action key. `Esc` or `Enter` returns to normal mode.

| Mode      | Key        | Common actions                                                                                                     |
| :-------- | :--------- | :----------------------------------------------------------------------------------------------------------------- |
| Pane      | `Ctrl+p` | `n` new, `d` split down, `r` split right, `x` close, `f` fullscreen, `w` toggle floating, `c` rename |
| Tab       | `Ctrl+t` | `n` new, `x` close, `r` rename, `←/→` or `1-9` switch                                                  |
| Resize    | `Ctrl+n` | arrows or `+` / `-`                                                                                            |
| Move pane | `Ctrl+h` | arrows                                                                                                             |
| Scroll    | `Ctrl+s` | arrows/PgUp/PgDn, `s` search, `e` open scrollback in `$EDITOR`                                               |
| Session   | `Ctrl+o` | `d` **detach**, `w` session manager                                                                      |
| Locked    | `Ctrl+g` | turns off all Zellij keys (use it when vim or another app needs `Ctrl` keys)                                     |
| Quit      | `Ctrl+q` | exit and kill the session                                                                                          |

Shortcuts that work without entering a mode:

| Key                                   | Action                        |
| :------------------------------------ | :---------------------------- |
| `Alt+n`                             | New pane                      |
| `Alt+←↑↓→` (or `Alt+h/j/k/l`) | Move focus between panes/tabs |
| `Alt+f`                             | Show/hide floating panes      |
| `Alt+=` / `Alt+-`                 | Resize pane                   |
| `Alt+[` / `Alt+]`                 | Cycle swap layouts            |

## 4. Run commands in panes (CLI, from inside a session)

```bash
# full form                                      # short form
zellij run -- htop                               # zellij r -- htop
zellij run --floating -- tail -f /var/log/syslog # zellij r -f -- tail -f /var/log/syslog
zellij run --direction down -- npm test          # zellij r -d down -- npm test
zellij run --close-on-exit -- make build         # zellij r -c -- make build
zellij edit ~/.bashrc                            # zellij e ~/.bashrc
```

## 5. Scripting with `zellij action`

```bash
# full form                                          # short form
zellij action new-tab --name logs                    # zellij ac new-tab -n logs
zellij action rename-tab editor                      # zellij ac rename-tab editor
zellij action new-pane --direction right             # zellij ac new-pane -d right
zellij action toggle-floating-panes                  # zellij ac toggle-floating-panes
zellij action dump-screen --path /tmp/pane.txt       # zellij ac dump-screen --path /tmp/pane.txt (no short for --path)

# Send an action to a different session (from outside it)
zellij --session work action new-tab --name build    # zellij -s work ac new-tab -n build
```

## 6. Simple layout file

`~/.config/zellij/layouts/dev.kdl`:

```kdl
layout {
    tab name="code" focus=true {
        pane command="nvim"
    }
    tab name="run" {
        pane split_direction="vertical" {
            pane command="htop"
            pane
        }
    }
}
```

Start it with `zellij --layout dev` (short: `zellij -l dev`).

## 7. Handy config options (`config.kdl`)

```kdl
default_layout "compact"     // slimmer UI
pane_frames false            // no borders around panes
copy_on_select true
scroll_buffer_size 50000
mouse_mode true
```

Or try them for one launch: `zellij options --simplified-ui true --pane-frames false` (`options` and these flags have no short form).
