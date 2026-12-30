# Changelog

## Unreleased

- [`kit.image`](docs/lua-kit.md#pictures) shows PNG pictures on Windows, if `rexkit` is installed. The kit is version 9.
- `install.ps1` can update `rexkit` while a block with pictures runs it.
- Rust blocks get drag events again: Rex reports them as `move`, which the generated Lua dropped.

## 0.2.11

- `rexkit try picture:FILE` saves what a block looks like as a PNG file, with its canvases, images and colors. So an AI agent can look at what it made. For macOS and Linux.
- `rexkit try size:COLUMNS,ROWS` gives the block another size, such as a phone's.

## 0.2.10

- [`kit.sound`](docs/lua-kit.md#sound) plays a short sound from a block. It comes out of your phone if that listens through Rex, and otherwise out of the computer.
- `rexkit sound` plays one, says where it went, and what a phone still needs. `rexkit sound off` silences all blocks made with RexKit.

## 0.2.9

- `rexkit share` also writes a recipe for each block, and its releases have what [rexpkg](https://github.com/bedirhangull/rexpkg) needs. Once the block is in the plugin registry with that recipe, `rexpkg install` installs it, also for people without RexKit.
- Fixed: a compiled block that was packed on a Mac had hidden files that can make Rex refuse it.
- The guides for AI agents start with testing: `rexkit check` and `rexkit try`.
- A canvas that is filled with one color also colors the cells below it. Rex can then carry the color into the space around the block, so that it fills the pane. See Rex's setting Fill Padding with Program Colors.

## 0.2.8

- [`kit.canvas`](docs/lua-kit.md#any-font-and-free-layouts) draws without the grid: any font and size, round corners, and buttons to click. This is experimental, and for macOS and Linux.
- [`kit.play`](docs/lua-kit.md#gifs-and-videos) plays GIFs and short videos inside a block, without sound.
- `kit.background` puts a picture or a gradient behind a block.
- `kit.image` keeps a picture's exact shape, whatever the size of Rex's cells.
- `rexkit-agents` has [`Workspace`](https://docs.rs/rexkit-agents/latest/rexkit_agents/struct.Workspace.html): it starts any agent with several repositories, and a memory that all agents in them share. It works with Claude Code, Codex, Antigravity, Gemini CLI, OpenCode and Copilot CLI, and changes none of their settings.
- `conversations` and `rexkit agent conversations` list those of all six agents. It knows that one is open if it was started with its ID.
- `Agent` has `Gemini`, `OpenCode` and `Copilot`, and `Agent::EVERY` lists all.

## 0.2.7

- [`rexkit wallpaper photo.jpg`](docs/wallpaper.md) puts a picture behind your shell, or another program, in a Rex pane. It's for macOS and Linux.

## 0.2.6

- [One kit for all blocks](docs/lua-kit.md#one-kit-for-all-blocks): `rexkit install`, `add` and `runtime` keep the latest kit in Rex's configuration, and every block with a copy from this version on uses it. So one update of RexKit updates them all, and `rexkit` restarts them. A block still works on its own, with its own copy.
- `rexkit runtime` lists the blocks whose copy is too old for this.

## 0.2.5

- [`kit.work`](docs/lua-kit.md#slow-work) runs a program or Lua code outside the block, and hands back the result, without Rex's limits for time and size.
- [`kit.image`](docs/lua-kit.md#pictures) shows a sharp picture inside a block. This is experimental, and for macOS and Linux. `kit.show_image` shows pictures in a pane beside it, everywhere.
- Blocks can [open files](docs/lua-kit.md#opening-files) from Rex's file browser and take dropped ones, with `opens`, `drops` and `on_open`. With `drags`, the user can drag files out of them. This is experimental, and for macOS and Linux.
- `kit.open` opens a file in the block that takes its type, or in one you choose. The runtime adds the action Open With… to Rex.
- Fixed: `live` and the runtime didn't start on a Mac where the Rex app had started the server. `rexkit check` and `try` now start Rex as the app does.
- [Photo Desk](https://github.com/ZBGC/rexkit-examples/tree/main/lua/photos), a block that shows all of this: pick, rate and caption photos.
- Fixed: `rexkit check` says where a mistake in the Lua is.
- Run `rexkit kit` in a block to get all of this, and `rexkit runtime` to update the runtime.

## 0.2.4

- [The runtime](docs/lua-kit.md#the-runtime): one helper that keeps the blocks of every plugin live, in place of one for each source. `rexkit runtime` installs it, and so do `install` and `add` for a block with `requires_runtime = true`.
- It follows every coding agent that reports its status, so a block gets them all with `agents = true`. `kit.go_to`, `kit.screen` and `kit.reply` work with them.
- [Agents](https://github.com/ZBGC/rexkit-examples/tree/main/lua/agents), a block that shows them with those that need you first.
- Blocks can [ask each other](docs/lua-kit.md#asking-another-block): `kit.ask` in Lua, and `RexCall::ask` in Rust. Feed and Notes answer with what is selected.
- [Hints for your editor](docs/lua-kit.md#editor-hints): completion and warnings for Rex's Lua functions and the kit's. `rexkit new` and `rexkit kit` write them.
- `rexkit-agents`: `ask_with` lets the user allow or deny what Claude Code wants to do, and `Answer::steps` has each thing that an agent did, with its changes and output. `ask` and `models` also know Codex.
- `rexkit new` makes a block in Lua, with the kit. Use `--rust` for one in Rust. `--lua` still works.
- `rexkit` can be installed without Rust, on macOS, Linux, and Windows.
- [A skill](skills/rex-blocks/SKILL.md) and an [`llms.txt`](llms.txt) for coding agents, and `rexkit --version`.
- Polled programs no longer hold up a block's other work, and stopping a program also stops what it started.

## 0.2.3

- [`rexkit.lua`](docs/lua-kit.md), a kit for blocks written in Lua, in one file. It keeps programs running that feed a block, such as a log or a chat, and hears Rex's events. `rexkit kit` adds it to a block.
- Blocks can say what they take, so blocks by different people can find each other: `accepts` in Lua, and `BlockLuaOptions::accepts` in Rust. The [convention](docs/block-messages.md) is open.
- The guide covers [what Rex has built in to draw with](docs/rex-blocks.md#drawing), such as lists and text fields.
- `rexkit check --config DIR FLAVOR` checks any plugin, however it is set up.
- A daily check shows [which public blocks work with which Rex](https://github.com/ZBGC/rexkit/tree/compat).
- `rexkit check` and `try` no longer fail now and then because a second Rex started in place of the hidden one.
- Two blocks to learn from: [Feed](https://github.com/ZBGC/rexkit-examples/tree/main/lua/feed) and [Notes](https://github.com/ZBGC/rexkit-examples/tree/main/lua/notes), which shows an Obsidian vault.

## 0.2.2

- `rexkit-agents`: `conversations()` lists the conversations that Claude Code and Antigravity have saved, with their projects, and which ones are open in a pane. `rexkit agent conversations` prints them for other languages.
- `RexCall::HERE` stands for the session that a block is in, for calls such as `session.new_window`.

## 0.2.1

- `rexkit check` explains why a block doesn't load or draw, and how to fix it.
- `rexkit try` presses keys in a block and prints what it shows, in a hidden copy of Rex.
- `rexkit new` writes an `AGENTS.md`, so a coding agent can build and test a block by itself.
- New crate `rexkit-agents`: what a coding agent changed each turn, asking one, its models, and its usage limits. The [format is open](docs/agent-data.md), and `rexkit agent` prints it for other languages.
- `rexkit share` writes a GitHub workflow that builds a block for macOS, Linux, and Windows, and `rexkit add OWNER/REPO` installs it without a compiler.
- `Task` runs slow work in the background, and brings its progress and result back to the block.
- Blocks can send each other messages, with an [open convention](docs/block-messages.md) that Lua blocks can follow too.
- Blocks can tell when they gain or lose the keyboard focus, with `on_focus`.
- A plugin from `generate_init_lua` no longer fails to load when its program isn't beside it, and also looks in `~/.cargo/bin`.
- The guide's advice on Windows paths in Lua is corrected.
- The review, chat, and usage blocks moved to [rexkit-examples](https://github.com/ZBGC/rexkit-examples).
- Fixed: `on_init` got an empty state, and not `None`, when a block was opened for the first time.
- Fixed: on Windows, Rex stopped a block's background processes as soon as the event was over. Run the block's `install` again to get this fix.

## 0.2.0

- Added the `rexkit-review` and `rexkit-chat` blocks.
- `rexkit-cli`: `rexkit new NAME --lua` makes a block that needs no compiler.
- `rexkit-api`: `RexClient::methods` has a typed method for each part of Rex's API that has schemas. A call for a session no longer fails when the client is set to use another.
- `rexkit-block`: widgets, background processes, options, resizing, pasting, and calls to Rex's API.
- Fixed: a block installed on Windows didn't load.
- The `pet` example is now `dev.rexkit.pet.cat`. Rex loads only one plugin for each prefix, and it shared one with the usage block.

Breaking changes:

- `rexkit-api`: `list_methods` returns full descriptors, and `describe_method` returns an `Option`. `ApiMethodSummary`, `parse_api_list_table`, and `parse_api_describe` are gone.
- `rexkit-block`: `BlockRequest`, `BlockResponse`, and `AgentStatus` have new fields.

## 0.1.0

First release.
