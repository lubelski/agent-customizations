# Claude customizations

Personal mods for [Claude Code](https://claude.com/claude-code), alongside the [Pi customizations](../pi/README.md) in this repository. Each mod is a Claude Code plugin with a hooks module, in its own folder under `mods/`. A mod installs by copying its folder into `~/.claude/skills/`, with no plugin marketplace.

## Included mods

- [`message-panels`](mods/message-panels) draws assistant replies and typed prompts as shaded panels (half-block caps by default, whole-row spacing with the `fontCompat` option), in a warm palette near Claude's orange. Tool calls shrink to one dim line each, such as `› Bash · git status`, and successful tool output stays hidden until ctrl+o. Rows keep one blank row between messages, never two.
- [`code-brackets`](mods/code-brackets) draws each fenced code block in an assistant reply as its language label, a muted `│` rule beside the highlighted code, and a short `└──` foot. Clicking the rule or the label copies that block's code, without fences or label. It works alone or inside `message-panels`, in either order.
- [`footer-links`](mods/footer-links) keeps a row of clickable task links above the prompt: tickets, pull requests, mock pages. The model sets them with a `set_footer_links` tool, `/footer-links` lists or clears them, and a resumed session gets them back from its transcript.

## To do

- **Slash command echo.** `message-panels` draws a command's output row in its dim style, but the echo above it (`❯ /model`, with the engine's gray chip) keeps the engine's drawing. The `UserMessage` hook does receive that row, as a `composer` row whose text is `/model`, and returns a dim `› /model` line, yet the engine draws its own. Open question: does the engine refuse a hook's tree for a command echo, or draw the echo outside the hooked site? The debug log (`claude --debug`) should say which.

## Install and update

There is no plugin marketplace. Claude Code loads any plugin folder under `~/.claude/skills/<name>/` as `<name>@skills-dir`, so installing a mod means copying its folder there, as if it had been written on the machine. Updating is the same copy again.

From the `claude/` directory of an up-to-date checkout, for each mod:

```sh
rsync -a --delete --exclude tests/ --exclude .claude-plugin/types/ mods/<mod>/ ~/.claude/skills/<mod>/
```

Then restart Claude Code, and check with `claude plugin list` that the mod shows as `<mod>@skills-dir` at the version in its `plugin.json`. The copy is plain local files: an edit made in `~/.claude/skills/<mod>/` holds until the next copy overwrites it.

A machine that installed the mods from the old `agent-customizations` marketplace removes those first:

```sh
claude plugin uninstall <mod>@agent-customizations
claude plugin marketplace remove agent-customizations
```

## Develop

Run the commands below from the `claude/` directory.

See [`AGENTS.md`](AGENTS.md) for the full workflow and the API behavior these mods depend on.

Run a session with a mod loaded from its folder, with edits hot-reloaded:

```sh
claude --plugin-dir mods/message-panels
```

Check a mod before committing:

```sh
claude plugin validate mods/message-panels
```

The engine writes the API types to `mods/<mod>/.claude-plugin/types/` when it loads the mod. Git ignores that folder. Once it exists, `npx -p typescript@5 tsc -p mods/<mod>` type-checks the mod. Run a mod's tests with `claude plugin test mods/<mod>`.
