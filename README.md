# Notchu plugin for Claude Code

Shows your Claude Code sessions in the Mac notch with [Notchu](https://gvaala.com/notchu/),
and lets you approve or deny Claude Code's permission requests from the notch.

The plugin adds Claude Code command hooks that send each hook event with `/usr/bin/curl` to a
private socket inside Notchu's own app container
(`~/Library/Containers/com.seven2nine.notchu/Data/notchu-hook.sock`), not to a network port.
Nothing leaves your Mac. If Notchu is not running, the request fails at once and Claude Code
carries on as usual, showing its own permission prompt.

## If you installed 1.0.0

Update now: run `claude plugin marketplace update notchu-claude-plugin`, then
`claude plugin update notchu@notchu-claude-plugin`, and restart your Claude Code sessions.
Version 1.0.0 sent prompts, tool input and your token to a network port on your Mac. When Notchu was
not using that port, another program on the same Mac could have used it to read them, or to approve
requests. Version 1.1.0 uses the private socket above instead.

## Requirements

- Claude Code **2.1.89 or later** (`claude --version`; update with `claude update`).
- Notchu from the Mac App Store running, with **Live approvals** switched on in Settings → Agents.
  The **Claude Code hooks** section there shows the socket Notchu listens on.

## Install

1. In Notchu, open Settings → Agents and click **Copy Plugin Token Line**. It copies a line like
   `export NOTCHU_HOOK_TOKEN='…'`.
2. Add that line to your shell profile (for example `~/.zshrc`) and open a new terminal.
   (Claude Code only sends the token from an environment variable, so the plugin cannot ask
   for it during setup.)
3. Install the plugin:
   ```
   /plugin marketplace add 729-Ventures/notchu-claude-plugin
   /plugin install notchu@notchu-claude-plugin
   ```
4. Restart your Claude Code sessions.

Prefer not to use a plugin? Notchu's **Copy Hooks Snippet** gives you the same hooks, with the
token included. Merge its `"hooks"` entries into the `"hooks"` section of your
`~/.claude/settings.json` yourself; don't paste it over the file, or your other settings are lost.

## What it sends

The JSON Claude Code gives every hook (session id, working directory, tool name and input), plus
these headers so the notch can point you back to the right terminal: `TERM_PROGRAM`,
`TERM_SESSION_ID`, `ITERM_SESSION_ID`, `TMUX`, `TMUX_PANE`. An unset variable is not sent.

## Notes

- The permission-request hook has a 605-second timeout. It is longer than Notchu's longest
  approval window, so changing the window in Notchu never needs a plugin update. Every other hook
  times out after 10 seconds: Notchu answers those at once, so a stuck Notchu can never hold up
  your prompts or tools for long.
- If the token in Notchu ever changes, update `NOTCHU_HOOK_TOKEN` too.

## For maintainers

This folder is the source of truth for the published `729-Ventures/notchu-claude-plugin` repo.
`hooks/hooks.json` is generated from `ClaudeHooksSnippet.pluginHooksJSON()` in the Notchu
package, and a package test fails if the two differ. Run `claude plugin validate .` before
publishing. `.claude-plugin/marketplace.json` makes the published repo its own one-plugin
marketplace (the install commands above). Licence: MIT (`LICENSE`). Bump `version` in
`.claude-plugin/plugin.json` with every published change, or `claude plugin update` keeps users on the old copy.
