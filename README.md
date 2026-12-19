# 🐾 Desktop Pet

[English](README.md) | [简体中文](README.zh-CN.md)

A pixel pet that lives on your Mac desktop and doubles as a live Claude Code status panel.

It breathes, wanders near its home position, reacts when clicked, and can be dragged anywhere. When connected to Claude Code, the bubble above its head shows whether tasks are running, waiting for confirmation, or complete. Drop a Finder folder onto the pet to open that project in Terminal and start Claude Code.

Eight characters are included: Hippo, Pikachu, Gardevoir, Giratina, Gundam, Little Mao, Luffy, and Zoro.

[Classroom guide in Chinese](COURSE_OPERATION_GUIDE.md) · Build a small Electron pet from scratch, then add animation, drag controls and chat.

## Features

- **Swappable characters** — each skin shares the same movement, expressions, affection, and interaction systems.
- **Desktop companion behavior** — idle breathing, short walks, click reactions, draggable home position, and transparent click-through outside the sprite.
- **Claude Code status** — monitors concurrent local sessions and shows running, approval-needed, and completed states without inventing a percentage.
- **Chat and web search** — open chat by double-clicking the pet or double-tapping Option; use an OpenAI-compatible provider with optional OpenRouter web search.
- **Optional Obsidian context** — retrieve relevant local notes before sending a question to the model.
- **Focus timer** — start 25, 45, or 60 minute sessions from the context menu.
- **Proactive interactions** — configurable check-ins and reminders.
- **Drag a project to Terminal** — drop a file or directory onto the pet to open Terminal and run `claude` in that location.
- **Affection progression** — conversations and completed tasks unlock additional expressions.

The pet works without an API key. Chat and note-assisted answers require your own compatible model key.

## Requirements

- macOS on Apple Silicon or Intel
- Node.js 18 or newer
- Optional: Python 3 with `pyobjc` for drag-and-drop Terminal launching

## Quick start

```bash
git clone https://github.com/realruian/desktop-pet.git
cd desktop-pet
npm install
npm start
```

The pet starts near the bottom-right of the main display. Use right-click → **Quit** to exit.

## Configuration

Use right-click → **Settings** to configure the model provider, API key, character, chat shortcut, Obsidian vault, and proactive interaction frequency. Settings are stored under:

```text
~/Library/Application Support/hema-desktop-pet/config.json
```

See [`config.example.json`](config.example.json) for the complete shape.

### Claude Code status hooks

The pet listens on `127.0.0.1:4319`. Claude Code hooks forward local session events to that endpoint. Hooks bundled with this repository work for the project itself; copy the same hook configuration to `~/.claude/settings.json` to monitor all projects. Restart already-running Claude Code sessions after changing hooks.

### macOS permissions

- Accessibility permission enables the global chat shortcut and automatic interaction with Terminal.
- Automation permission allows drag-and-drop project launching through Terminal.
- API keys remain in the main process and are not exposed to renderer windows.

## Development

```bash
npm test
npm run check:assets
npm run build
npm run verify:package
```

## Repository layout

```text
main.js              Electron main process, windows, IPC, hooks, chat, and timers
preload*.js          Allowlisted IPC bridges for each window
renderer/            Pet, chat, settings, and drag-catcher interfaces
assets/characters/   Character animation frames and meta.json files
lib/                 Configuration and chat-request helpers
tests/               Node.js tests
config.example.json  Configuration reference
```

See [SPEC.md](SPEC.md) and [SPEC2.md](SPEC2.md) for detailed implementation notes.

## Technology

Electron · Canvas 2D · Web Audio API · Node.js HTTP · AppleScript

The renderer uses `contextIsolation` with `nodeIntegration` disabled and communicates through allowlisted preload APIs.

## License

Released under the MIT License.
