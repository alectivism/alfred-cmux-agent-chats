## Setup

In cmux Settings, open the Automation section and set Socket Control Mode to Automation. The default mode only lets programs started inside cmux control it, so Alfred is refused until you change it.

## Usage

Start a coding-agent chat in a new [cmux](https://cmux.com) tab via the `agent` keyword. Type what you want done, then pick the project folder. Start with a folder's name to skip the list.

![Starting a chat](images/new.png)

* <kbd>↩</kbd> Start the chat with the default agent.
* <kbd>⌘</kbd><kbd>↩</kbd> Start it in Claude Code.
* <kbd>⌥</kbd><kbd>↩</kbd> Start it in Codex.
* <kbd>⌃</kbd><kbd>↩</kbd> Start it in Antigravity.
* <kbd>⇧</kbd><kbd>↩</kbd> Start it in Grok.

The chat opens in the sidebar item that already holds tabs for that folder, or in a new one. What you typed becomes the chat's first message.

Search open and recent chats via the `chats` keyword.

![Searching chats](images/chats.png)

* <kbd>↩</kbd> Switch to the chat's tab, or resume it in a new tab if it is closed.
* <kbd>⇥</kbd> Write a message to the chat.
* <kbd>⌘</kbd><kbd>↩</kbd> Copy the session ID.
* <kbd>⌃</kbd><kbd>↩</kbd> Reveal the chat's folder in Finder.

After <kbd>⇥</kbd>, type the message and press <kbd>↩</kbd> to send it without leaving what you are doing, or <kbd>⌘</kbd><kbd>↩</kbd> to send it and switch to the chat. A message to a closed chat resumes it in a new tab.

![Messaging a chat](images/message.png)

Configure the Hotkeys for faster triggering.

Project folders, which agents you use, the default agent, extra arguments for each agent, and where new tabs open are set in the Workflow’s Configuration. Uncheck an agent you don’t use and its key and chats disappear.
