# AI Assistant for Open Integration Engine

<img width="1469" height="780" alt="The AI Assistant in the OIE Administrator" src="https://github.com/user-attachments/assets/e1e8a424-7fa6-4dc2-87d9-90db967c58db" />

The AI Assistant puts an AI chat inside the Open Integration Engine (OIE) Administrator and the OIE web administrator. Ask a question in plain language and the assistant looks up the answer on your OIE server: channels, messages, errors, logs, scripts, code templates and server status. It can also propose changes, such as a script fix or a redeploy, but those only run after you approve them.

It works with **Claude** (Anthropic), **OpenAI**, **Mistral** or a **local model** behind an OpenAI-compatible API (for example Ollama or vLLM).

> **Unofficial plugin.** This is a community-built plugin. It is not affiliated with, endorsed by or supported by Anthropic. Claude and Anthropic are trademarks of Anthropic, PBC.
>
> **Your responsibility.** Each organization that installs the plugin is responsible for its own use of it: the legal basis and the data processing agreement with the AI provider for any patient data it sends, and the changes its users approve in OIE. The plugin is provided as is, without warranty ([Mozilla Public License 2.0](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/blob/main/LICENSE)).

## What you can ask

See [[Use cases|Use-Cases]] for screenshots of the assistant at work.

- "Which channels have errors, and why?"
- "Explain why this message was filtered."
- "What does the transformer in this channel do?"
- "Is this code template used anywhere?"
- "Which channels keep messages forever?"

## In short

| | |
| --- | --- |
| **Reads on its own** | Channels, messages, events, server log, code templates, global scripts, queues and storage, Configuration Map keys (never values) |
| **Changes only with your approval** | Deploy, start, stop, reprocess, send, script/filter/transformer changes, channel descriptions, new channels |
| **Masks patient data** | HL7 v2, FHIR, GDT, EDIFACT, Dutch BSN and your own patterns, before anything leaves the server |
| **Respects OIE permissions** | Every tool checks your own OIE permission; actions need a separate permission |
| **Works in both clients** | The Swing Administrator and the web administrator (with the Web Support extension) |

## Wiki pages

- [[Use cases|Use-Cases]]: six common tasks, with screenshots
- [[Installation and setup|Installation-and-Setup]]: requirements, installing, the API key, providers and models
- [[Using the assistant|Using-the-Assistant]]: where to find it in the Swing and web administrator, the chat window, conversations
- [[Features]]: explaining errors and code, documenting channels, checking channels for weak spots, queues and storage, find usages
- [[Actions and approval|Actions-and-Approval]]: what the assistant can change and how you approve it
- [[Privacy and masking|Privacy-and-Masking]]: what is masked and reviewing data before it is sent
- [[Permissions]]: the plugin's own permissions and the OIE permissions per tool
- [[Usage and costs|Usage-and-Costs]]: spend, tokens and keeping costs down
- [[Troubleshooting]]: common problems, working without internet or behind a proxy, known limitations

## Versions

The latest release is on the [releases page](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/releases).

## More

- [User Manual](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/blob/main/docs/USER_MANUAL.md): the complete manual, kept with the source
- [Issues](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/issues): questions, bugs and feature requests
- Training: the online course [AI Assistant for Eclipse OIE](https://eclipse-oie.moodiy.cloud/course/view.php?id=3) at the Academy for Eclipse OIE, with quizzes and hands-on exercises
