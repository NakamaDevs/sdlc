# REX

Optional Q&A for agent supervision from a phone with Rex and Moshi.

Use [REMOTE-ACCESS.md](REMOTE-ACCESS.md) for the access model and [HERDR.md](HERDR.md) for the Herdr profile.
This guide records versions Rex 1.0.1, moshi-hook 0.4.77, and Herdr 0.9.1. Verify each command against the installed help.

## Q: What problem does this profile solve?

A person starts agents on one or more hosts and then leaves the desk. The agents continue. The phone shows a notification when an agent stops, fails, or needs an approval.

The profile uses two tools with separate functions:

| Part | Runs on | Function |
| --- | --- | --- |
| Rex server | Each host | Keeps sessions, tabs, and panes alive. Restores them after a restart. |
| Rex client | Mac, iPhone, iPad, CLI | Shows the sessions of one or more servers. |
| `moshi-hook` | Each host | Receives agent hook events. Sends them to Moshi. Reads and controls Rex panes for the phone. |
| Moshi app | Phone | Shows the inbox, push notifications, approvals, and a terminal view. |

Rex does not send push notifications to a phone. The Rex documentation lists that function as a plan.
Rex shows program status in its own apps and sends system notifications on the computer.
Moshi sends the push notifications. Without `moshi-hook` on a host, Moshi cannot see the Rex sessions of that host.

The host must stay awake. A suspended host stops its agents.

## Q: How do the parts connect?

1. An agent starts in a Rex pane. Rex sets `REX_BLOCK` in that pane.
2. The agent runs its hooks. The Rex hook gives the agent its session and pane. The Moshi hooks report each event to the local `moshi-hook` daemon.
3. The daemon sends the event to the Moshi service. The service sends a push notification to the phone.
4. The person answers on the phone. The daemon reads the pane, confirms that the prompt did not change, and sends the keys.
5. The terminal view and Chat View in Moshi use an SSH connection from the phone to the host.

Each host has its own Rex server and its own `moshi-hook` pairing. All pairings point to the same Moshi account, so one phone receives the events of all hosts.

## Q: How do we set up one host?

Do this procedure on each host. The commands are the same on each host. Only the host label and the pairing token change.

1. Install Rex. On macOS, install Rex for Mac, which includes the server. On Linux, use the installer from the Rex installation page, then run `rex server install`.
2. Install the Rex skill and hook for the agents: `rex skill setup`. Add `--session-naming` only if agents must name sessions.
3. Install `moshi-hook` with the installer from the Moshi install page. The installer starts the daemon as a background service.
4. In the Moshi app, open the setup guide and copy the pairing token.
5. Pair the host: `moshi-hook pair --token <token> --name <label>`.
6. Install the agent hooks: `moshi-hook install`.
7. Restart the daemon: `moshi-hook service restart`.
8. Apply the notification settings in the next section.
9. Turn on end-to-end encryption: `moshi-hook e2ee enable`. Then connect the phone to the host through SSH one time.
10. Prepare SSH access for the phone: `moshi-hook host setup`.
11. Restart each agent that was running. An agent reads its hooks only at startup.

Verify the host:

```sh
rex server status
rex skill status
moshi-hook status
moshi-hook doctor
moshi-hook rex ls --json
```

`moshi-hook doctor` must report the daemon, the pairing, the Rex server, and the hooks of each agent in use.
`moshi-hook rex ls --json` must show `"running": true` and the session list.

Keep the pairing token out of repositories, chat, and shell history files that sync. The token is a credential.
On headless macOS, the Keychain can be locked. Unlock it, or use `--store file` and protect that file.

## Q: How do we connect the clients?

For Rex clients, select one listener for each server. SSH is the recommended start, because it uses existing keys:

```sh
rex hosts add <label> ssh://<user>@<host>
rex -S <label> ls
```

The built-in Tailscale listener is the alternative. Start the server with `--tailscale`, or run `rex server tailscale on`.
Run `rex server tailscale pair` to show a QR code for Rex for iOS.
A tagged Tailscale device has no owner, so the server must allow tailnet members. Restrict access with tailnet grants.

Rex trusts a caller by its connection only. Do not use a listener that accepts anonymous callers.
On Linux, enable linger for the account. Without linger, logout stops the personal server and its sessions.

For the Moshi app, add each host through the QR code or link from `moshi-hook host setup`.
The phone needs network access to the SSH port of the host, through the private network.

## Q: Which notification settings do we use?

Read the current values with `moshi-hook set`. Change one with `moshi-hook set <name> <value>`.

| Setting | Use | Reason |
| --- | --- | --- |
| `suppress-push-while-unlocked` | `off` | With `on`, an unlocked Mac sends no visible push. A person who leaves the desk without a screen lock gets no alert. |
| `suppress-nested-agent-push` | `off` | With `on`, an agent that another agent started sends no event and no approval request. Delegated agents become silent. |
| `suppress-push-without-mux` | `on` | An agent outside a multiplexer has no pane to open from the phone. |
| `mute-push` | `off` | With `on`, completion and error events arrive without a banner. |

Select `on` for the first two settings only when a person always works at the host.

On the phone, allow notifications for Moshi in the system settings. Turn on Live Activity in the Moshi notification settings if lock-screen status is necessary.

In Rex for Mac, the program activity settings control tab indicators, system notifications, the Dock badge, and sounds on the computer. These settings do not change phone notifications.

## Q: Which hooks does each tool install?

Each tool writes its own entries into the agent configuration files. Each tool leaves the entries of other tools in place.

| Tool | Agent | Location | Hook events |
| --- | --- | --- | --- |
| Rex | Claude Code | `~/.claude/settings.json` | `SessionStart` |
| Rex | Codex | `~/.codex/hooks.json` | `SessionStart` |
| Rex | OpenCode, Pi | Skill only | None |
| Moshi | Claude Code | `~/.claude/settings.json` | `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PermissionRequest`, `Notification`, `Stop`, `SessionEnd` |
| Moshi | Codex | `~/.codex/hooks.json` | `SessionStart`, `UserPromptSubmit`, `PermissionRequest`, `Stop` |
| Moshi | OpenCode | `~/.config/opencode/plugins/moshi-hooks.ts` | Plugin |
| Moshi | Other agents | See the Moshi hooks page | Agent-specific |
| Herdr | Claude Code | `~/.claude/hooks/herdr-agent-state.sh` | `SessionStart` |
| Herdr | Codex | `~/.codex/herdr-agent-state.sh` | `SessionStart` |
| Herdr | OpenCode | `~/.config/opencode/plugins/herdr-agent-state.js` | Plugin |

What each hook does. The Rex and Herdr lines come from the hook source. The Moshi lines come from the event names and the Moshi documentation:

- **Rex `SessionStart`** runs `rex __internal session-start --agent <agent>`. It tells the agent that it runs in Rex and gives the pane identifier. For Claude Code, it also reports the conversation to Rex, so that Rex can resume it after a server restart. With session naming on, it tells the agent to name the session.
- **Moshi `SessionStart` and `SessionEnd`** open and close the agent record in Moshi. `SessionEnd` ends the Live Activity.
- **Moshi `UserPromptSubmit`** marks the agent as working.
- **Moshi `Stop`** marks the turn as complete and sends the completion event.
- **Moshi `PermissionRequest` and `Notification`** send an approval request. The `Notification` matcher is `permission_prompt`.
- **Moshi `PreToolUse` and `PostToolUse`** have the matchers `AskUserQuestion` and `ExitPlanMode`. They send a question or a plan to the phone and clear it after the answer.
- **Herdr `SessionStart`** reports the agent session to the Herdr server socket, so that Herdr can identify and resume the agent. It exits immediately when `HERDR_ENV` is not `1`. Outside a Herdr pane, it does nothing.

Moshi also adds a Claude Code plugin directory through `CLAUDE_CODE_PLUGIN_DIRS`. That plugin sends the next-prompt suggestion to Chat View.
Moshi adds the `moshi-visuals` skill when inline visuals are on.

Other tools can add hooks to the same files, for example a shell history tool. Do not remove an entry that you cannot identify.

List the installed hooks of Claude Code:

```sh
jq -r '.hooks | to_entries[] | .key as $e | .value[] | (.matcher // "") as $m | .hooks[] | [$e, $m, .command] | @tsv' ~/.claude/settings.json
```

Ask each tool for its own view:

```sh
rex skill status
moshi-hook doctor
herdr integration status
```

## Q: What replaces each Herdr function?

| Herdr function | Replacement in this profile | Limit |
| --- | --- | --- |
| Agent session report through the Herdr hook | Rex `SessionStart` hook | Rex resumes Claude Code and Pi. Other agents restart as a shell in the same directory. |
| Agent status in the Herdr sidebar | Program status in Rex tabs, and agent status in the Moshi sidebar | Rex shows only the status that a program reports. |
| Approvals on the phone | Moshi inbox through `moshi-hook` | No difference. |
| Session picker on the phone | Moshi session picker through `moshi-hook` | Rex has no shortcut panel, no swipe gestures, and no session deep links in Moshi. |
| `herdr pane read` and `herdr pane wait-output` | `rex capture` and `rex wait` | None. |
| Worktree commands | Herdr, or `git worktree` | Rex does not manage worktrees. |

Do not run agents in both multiplexers on one host. Two session lists hide work.

## Q: How do we remove the Herdr agent integrations?

Remove them when no agent on the host runs in a Herdr pane. Keep the Herdr program if the team uses it for worktrees.

1. Record the current state: `herdr integration status`.
2. Make a dated copy of each agent configuration file that the status output names.
3. Remove each integration that shows `current` or `outdated`: `herdr integration uninstall <agent>`.
4. Verify that Herdr shows `not installed` for each agent.
5. Verify that the other hooks stay in place: `rex skill status` and `moshi-hook doctor`.
6. Restart each agent.

To restore an integration, run `herdr integration install <agent>`.

## Q: How do we add our own hooks and notifications?

Do not edit a hook file that a tool manages. A reinstall replaces it. Put a new hook in a separate file and a separate configuration entry.
Name a hook by its function, not by the multiplexer. Keep each hook fast, and make it exit `0` when its tool is absent.

For scripts and long jobs, use the `moshi-hook` commands. They need no agent:

```sh
mise run verify && moshi-hook notify "verify passed" || moshi-hook notify --error "verify failed"
moshi-hook ask "Start the release?" && mise run release
id=$(moshi-hook job start --source backup "Backup")
moshi-hook job update "$id" --progress 50 --message "half complete"
moshi-hook job end "$id"
```

`notify` and `job` are best effort and exit `0` when Moshi is not reachable. Use `notify --strict` when delivery is evidence.
`ask` blocks until the answer arrives. It exits `0` for approval, `1` for denial, `3` for a timeout, and `4` when Moshi is not reachable.
When Moshi is not reachable and the input is a terminal, `ask` asks in the terminal. Use `--require-remote` to prevent that.

A program can report its own status to Rex with the Program Status Protocol. The states are `idle`, `working`, `done`, `blocked`, and `error`:

```sh
printf '\e]7501;state=working:app=backup\e\\'
```

A Rex Lua script can react to `terminal.program_status_changed` and other events. Use that for automation in Rex, not for phone notifications.

## Q: What are the privacy and safety rules?

- Agent events leave the private network. They go to the Moshi service and to the push service of the phone vendor.
- An approval request can contain a full command, a path, or a prompt. Turn on end-to-end encryption on each host.
- With end-to-end encryption, a phone gets the key only through its own SSH connection to the host.
- Terminal data, Chat View, and diffs go directly between the phone and the host.
- An approval from the phone has the same effect as an approval at the keyboard. Read the full request before you approve it.
- Do not approve a destructive or outward-facing action from a lock-screen banner. Open the pane first.
- Keep the Rex server on local sockets, SSH, or the private network. Do not publish a listener.
- Revoke access for a lost phone: `moshi-hook host list`, `moshi-hook host revoke`, and the device list of the private network.
- Remove a host from service with `moshi-hook unpair`, `moshi-hook uninstall`, and `rex skill remove`.

## Q: How do we accept the setup of a host?

| Check | Expected result |
| --- | --- |
| `moshi-hook doctor` | No failed check for the agents in use |
| `moshi-hook notify "test"` | A push notification arrives on the phone |
| An agent in a Rex pane requests a permission | An approval request arrives, and the phone answer reaches the pane |
| The same request is answered at the keyboard | The request closes on the phone |
| An agent finishes a turn while the host is unlocked | A completion notification arrives |
| A delegated agent requests a permission | An approval request arrives |
| The Rex server restarts | Sessions and tabs return, and Claude Code resumes its conversation |
| The phone disconnects and connects again | The session and the job continue |
| An agent starts outside Rex | No push notification arrives |

Record the tool versions, the date, and each failed check in the work item.

## References

- [Rex documentation](https://www.superlogical.com/rex/docs)
- [Rex agent setup](https://www.superlogical.com/rex/docs/automate/agent-skill)
- [Rex Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status)
- [Rex session restore](https://www.superlogical.com/rex/docs/features/session-restore)
- [Rex remote access](https://www.superlogical.com/rex/docs/linux/remote-access)
- [Rex Lua events](https://www.superlogical.com/rex/docs/automate/lua-events)
- [Rex privacy and telemetry](https://www.superlogical.com/rex/docs/reference/privacy)
- [Moshi and Rex](https://getmoshi.app/docs/rex)
- [Moshi multiplexer support](https://getmoshi.app/docs/multiplexer)
- [Moshi hooks](https://getmoshi.app/docs/hooks)
- [Moshi hook installation](https://getmoshi.app/docs/install-moshi-hook)
- [Moshi hook settings](https://getmoshi.app/docs/hook-settings)
- [Moshi notifications](https://getmoshi.app/docs/notifications)
- [Moshi end-to-end encryption](https://getmoshi.app/docs/e2ee)
- [Herdr](https://herdr.dev/)
