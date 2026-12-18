# Agent Chats for cmux

An [Alfred](https://www.alfredapp.com) workflow that starts, finds and messages coding-agent chats in [cmux](https://cmux.com) tabs. It works with Claude Code, Codex, Antigravity (`agy`) and Grok.

![Starting a chat](gallery/images/new.png)

## Download

Get the `.alfredworkflow` file from the [latest release](https://github.com/alectivism/alfred-cmux-agent-chats/releases/latest) and open it. Alfred asks for your projects folder on install.

## Requirements

- macOS 14 or newer (cmux needs it) and Alfred 5 or newer with the Powerpack. Tested on Alfred 6.0.6 and macOS 27.2.
- cmux 0.65 or newer. Tested on 0.65.2.
- At least one agent CLI on your `PATH`: `claude`, `codex`, `agy` or `grok`. If the one you pick is missing, the new tab says so and links to its install page.
- `/usr/bin/python3`, which comes with Apple's Command Line Tools. macOS offers to install them the first time it is needed.

## Setup

In cmux Settings, open the Automation section and set Socket Control Mode to Automation. The default mode only lets programs started inside cmux control it, so Alfred is refused until you change it. Automation mode lets any program running as your user control cmux, the same access Alfred already has to your terminal.

## Usage

Start a chat via the `agent` keyword: type what you want done, then pick the project folder. Start with a folder's name (`agent api-server add rate limits`) to skip the list. The note becomes the chat's first message, and the tab opens in the cmux sidebar item that already holds tabs for that folder.

| Key | Starts the chat in |
|---|---|
| <kbd>↩</kbd> | the default agent (Claude Code unless you change it) |
| <kbd>⌘</kbd><kbd>↩</kbd> | Claude Code |
| <kbd>⌥</kbd><kbd>↩</kbd> | Codex |
| <kbd>⌃</kbd><kbd>↩</kbd> | Antigravity |
| <kbd>⇧</kbd><kbd>↩</kbd> | Grok |

Search open and recent chats via the `chats` keyword. <kbd>↩</kbd> switches to the chat's tab, or resumes a closed chat in a new tab. <kbd>⇥</kbd> fills in `@<id> `: type a message and press <kbd>↩</kbd> to send it without leaving what you are doing, or <kbd>⌘</kbd><kbd>↩</kbd> to send it and switch to the chat. <kbd>⌘</kbd><kbd>↩</kbd> on a chat copies its session ID, and <kbd>⌃</kbd><kbd>↩</kbd> reveals its folder in Finder.

![Searching chats](gallery/images/chats.png)

The `cmux` keyword does both from one list. With nothing typed it shows Open cmux (so ↩ still opens the app), your recent chats, then a new chat in each folder. Typed words match chats and also offer to start a chat with those words as the note; `cmux api-server add rate limits` starts a chat in that folder, and `cmux @<id> <message>` messages a chat.

## Configuration

To change these, open Alfred Preferences, select Agent Chats for cmux under Workflows, and click Configure Workflow.

| Setting | Default | What it does |
|---|---|---|
| New Chat Keyword | `agent` | Starts a chat. |
| Search Keyword | `chats` | Finds, opens or messages a chat. |
| Everything Keyword | `cmux` | Chats and folders in one list. |
| Projects Folder | none, required | Each folder inside it is a project. |
| More Folders | empty | Other project folders, one path per line. |
| Agents | all four on | Uncheck the agents you don't use: their modifier key stops working and their chats leave the `chats` list. |
| Default Agent | Claude Code | The agent <kbd>↩</kbd> starts. If it is turned off, <kbd>↩</kbd> starts the first agent that is on. |
| New Tabs Open | with other tabs for the same folder | Or always in a new sidebar item. |
| Switch to cmux | on | Off keeps new and resumed chats in the background. |
| Arguments for each agent | empty | Added to every command for that agent, for example `--permission-mode plan` for Claude Code. |

To use a cmux CLI outside `/Applications/cmux.app`, `~/Applications/cmux.app`, `/opt/homebrew/bin` or `/usr/local/bin`, add a workflow variable named `cmux_path` with its full path. The workflow runs whatever file that variable names.

## How it works

The workflow is one Python file, [`workflow/agentchats.py`](workflow/agentchats.py), that uses only the Python standard library and the cmux command-line tool:

- `cmux current --json` lists chats open in tabs, with their state. `cmux vault sessions --json` lists recent closed chats; it takes several seconds, so the workflow keeps a copy in Alfred's cache folder and refreshes it in the background at most once a minute.
- A new or resumed chat runs from a one-use shell script in Alfred's cache folder. Your note and the agent's arguments are quoted inside that script, so nothing you type is ever read as a shell command, and the script deletes itself when it starts.
- Before a message is typed into a tab, the workflow checks with `ps` that the agent is the program in the foreground of that tab's terminal, so a message never lands in a plain shell after the agent quits. cmux itself refuses to type over unsent text or into an open question, and the workflow tells you when that happens.

The workflow makes no network requests and reads no chat transcripts. It sees chat titles, folders and session IDs that cmux reports.

## Building from source

```sh
python3 build.py                                   # writes workflow/info.plist and dist/*.alfredworkflow
/usr/bin/python3 -m unittest discover -s tests    # tests, no cmux needed
python3 assets/make_icon.py                        # redraws the icon (needs Pillow)
```

`assets/demo/fake-cmux.py` stands in for cmux with made-up chats, for screenshots.

## AI disclosure

I designed this workflow, and Claude Code, Anthropic's coding agent, wrote most of its code. It started as my own launcher, which I use every day in cmux, and this public version was rewritten from it.

## License

MIT
