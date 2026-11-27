# Using the assistant

Start from the place your question is about. *Ask AI Assistant* there sends the selection along as **context**, so you don't have to name it. The context shows at the top of the chat. *No context* means the assistant looks at the whole server.

## In the Administrator (Swing)

| Place | How | Context sent along |
| --- | --- | --- |
| Left menu, **Other** | *AI Assistant* | None: questions about the whole server |
| **Dashboard** | Task or right-click, *Ask AI Assistant* | Selected channel(s) or connectors |
| **Dashboard** | Task or right-click, *Check channels* | Selected channels, or all channels (see [Features](Features#checking-channels-for-weak-spots)) |
| **Dashboard** | Task or right-click, *Check queues and storage* | None: all queues and message storage (see [Features](Features#queues-and-message-storage)) |
| **Message browser** | Task or right-click, *Ask AI Assistant* | Selected message (channel, message ID, connector) |
| **Message browser** | Task or right-click, *Explain error* | Selected message; a diagnosis of why it failed |
| **Channel editor** | Task or right-click, *Ask AI Assistant* | The open channel (its saved version) |
| **Channel editor** | Task or right-click, *Document channel* | The open channel; the assistant writes its documentation |
| **Channel editor** | Task or right-click, *Check channel* | The open channel; checked for weak spots |
| **Channel editor** | Task or right-click, *Write description* | The open channel; a proposal for its Description |
| **Code Templates** | Task or right-click, one template selected | The template and its library |
| **Global Scripts** | Task or right-click, *Ask AI Assistant* | The deploy, undeploy, preprocessor and postprocessor scripts |
| **JavaScript editors** | Right-click in the code, *Explain with AI Assistant* | The channel, template or global scripts, plus the selected code |

The chat window stays open next to the Administrator, so you can keep working while the assistant answers.

*(next release)* On a server set to *Test data only* or *Mixed data*, a **Mask data** checkbox at the top of the chat window lets you send questions unmasked. With *Mixed data* every new conversation starts masked again; see [Privacy and masking](Privacy-and-Masking#turning-masking-off-for-test-data).

## In the web administrator

The web administrator gets the same assistant once the **Web Support** extension is installed on the engine. Conversations, masking (including the *Mask data* checkbox, next release), permissions and approvals work exactly as in Swing.

| Place | What you get |
| --- | --- |
| Left rail, **Plugins > AI Assistant** | The chat as a full page |
| **Channel editor**, tab **AI Assistant** | The chat with the open channel as context |
| **Channels** view, right-click | *Ask AI Assistant*, *Document channel*, *Check channel* or *Write description* |
| **Dashboard**, tab **AI Assistant** (in the strip with *Server Log*) | *Ask AI Assistant* about the selection above, *Check channels* (or *Check all channels*), or *Check queues and storage*; the chat opens in a dialog |
| **Message browser**, right-click | *Ask AI Assistant*, or *Explain error* (web admin API 4.7+) |
| **Code Templates**, right-click | *Ask AI Assistant* about the selected template |
| **Script editors**, right-click in the code | *Explain with AI Assistant* |
| **AI Assistant page**, buttons | **Global Scripts**, **Document channel**, **Check channel**, **Write description**, **Queues and storage** |
| **Command palette** (Ctrl+K) | *AI Assistant*, *Check queues and storage*, *Check all channels for weak spots*, *Ask AI Assistant about Global Scripts* |
| **Settings**, tab **AI Assistant** | The same settings as in Swing; save with the page's own *Save* |

![The AI Assistant tasks in the web Channels view](images/channel-tasks.png)

![The AI Assistant tab on the web Dashboard](images/dashboard-ai-tab.png)

![Explain error and Ask AI Assistant in the web message browser](images/message-browser-explain-error.png)

Notes:

- The web Global Scripts view has no *Ask AI Assistant*; use the **Global Scripts** button on the AI Assistant page.
- The web Dashboard's task pane and right-click menu cannot be extended by plugins, which is why its items are on the **AI Assistant** tab below the channel table.
- Open the Dashboard once before searching for "AI Assistant" with Ctrl+K. Searching earlier crashes the palette ([oie-web-client#65](https://github.com/gibson9583/oie-web-client/issues/65)).

## The chat

- Type your question and press **Ctrl+Enter** (or click *Send*).
- While it works, the assistant shows which tools it uses. The answer appears while the model writes it.
- **Stop** aborts the running question, also halfway through an answer.
- **New conversation** starts over with an empty history.
- **Conversations…** lists your earlier conversations; choose one and click *Continue*.
- **Export…** saves the conversation as a Markdown file.
- **Save answer…** saves only the last answer as a Markdown file, named after its first heading. Use it for a channel's documentation.
- **Copy** above a code block copies that block exactly, without the Markdown fences.

**Suggested questions**. With a context, two to four buttons appear under the context line, for example *Explain what this channel does.* or *Why did this message fail?*. Clicking one sends it as your question. They are fixed per kind of context, so they appear at once and cost nothing, and they disappear once the conversation has a question.

![The AI Assistant page with a message as context, suggested questions and the Explain error question filled in](images/chat-page.png)

**Save first.** Unsaved changes in the channel editor are not visible to the assistant. Only *Explain with AI Assistant* takes the code straight from the editor.

## Conversations

Conversations are visible only to the user who started them. By default they live only in the OIE server's memory and are cleared 4 hours after last use or when the service restarts.

With *Settings > AI Assistant > Keep conversations* set to a number of days, each conversation is also saved on the server after every question, and can be continued after a restart:

- Saved is what was sent to the AI model, so masked. The exception (next release): questions sent with *Mask data* off on a test or mixed-data server are saved as sent, unmasked.
- The files are in the OIE application data folder, under `claude-assistant/conversations/<user ID>/`.
- A conversation not used for longer than the setting is removed automatically. Setting it back to 0 removes all saved conversations.
- Uninstalling the plugin removes all saved conversations right away, and its settings (including the API keys) at the next restart.

**Export** saves a conversation as Markdown: every question, the tools used, the answers and the approved actions, with patient data masked as `***` (except in questions marked *Masking is off*).
