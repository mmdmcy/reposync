# reposync

Dirty-work guard for a folder of Git repositories: it fetches remote refs and warns about work left uncommitted or unpushed too long.
It never commits and never pushes.

Kept for reference, no further work: [GitDCY](https://github.com/mmdmcy/gitdcy)'s `rules scan` and `rules check` with a `[hygiene]` table cover the same reminders.


## Layout

- `reposync`: The command, one Bash script.
- `install.sh`: Copies it to `~/.local/bin`, writes a default config, installs the systemd user units.
- `systemd/`: User units: `warn` hourly, `sync` every 6 h, `session-end` at logout.
- `reposync.conf.example`: The config file with its defaults.
- `tests/smoke.sh`: Offline test: clean, dirty, unpushed and remote-backed repositories, fetch throttle, notification.


## Status

| Check            | Linux |
|------------------|-------|
| `tests/smoke.sh` | Y     |

Linux with systemd user units. No root needed; everything stays under `$HOME`.


## Use

```sh
./install.sh
systemctl --user daemon-reload
systemctl --user enable --now reposync-warn.timer reposync-sync.timer
```

| Command | Does |
|---------|------|
| `reposync status` | Every repository: worktree state, unpushed commits, age of the last local change. |
| `reposync warn` | Warns on stderr and by notification about work older than `stale_hours`. Offline; a cooldown per repository. |
| `reposync sync` | `git fetch --prune origin` for each repository with a remote, at most once per `fetch_min_hours`. Never touches the worktree. |
| `reposync install` | The same install as `install.sh`, from the script itself. |

Config, `~/.config/reposync/config` (`REPOSYNC_CONFIG` overrides it):

```ini
repo_root=$HOME/Documents/github
# repo_root_append=$HOME/Documents/gitlab
stale_hours=8
fetch_min_hours=6
notify_cooldown_hours=24
# notify_command=notify-send -u normal
```

Needs Bash and Git; `notify-send` or a `notify_command` for notifications.


## Test

```sh
bash tests/smoke.sh
```


## License

MIT, see [LICENSE](LICENSE).
