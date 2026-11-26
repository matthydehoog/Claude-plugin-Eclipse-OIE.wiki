# Features

## What the assistant can read

The assistant uses these read tools on its own, without asking. They change nothing.

| Tool | What it returns |
| --- | --- |
| Server info | Version, status, JVM and OS, memory and disk space |
| List channels | All channels with deploy state and counters, channels with errors first |
| Get channel | Full channel configuration: connectors, filters, transformers, scripts |
| Channel scripts | Every script in a channel with its location |
| Channel overview | A readable summary of a channel: settings (secrets hidden), what each filter rule and transformer step really does, scripts, code template libraries and Configuration Map keys used |
| Channel statistics | Counters per connector for one channel |
| Queues and storage | Queue sizes and ages, send attempts and last errors; stored messages, size and pruning per channel; database size and the Data Pruner |
| Search messages | Messages by status, period or text, optionally with (masked) content |
| Get message | One message with all its content, maps and errors |
| Events | Audit and server events: deploys, errors, logins |
| Server log | The most recent lines of the OIE server log |
| Code templates | Libraries, templates, their code and linked channels |
| Global scripts | The global deploy, undeploy, preprocessor and postprocessor scripts |
| Configuration Map | The keys only; values are never returned |
| Check channel | Known weak spots in one or all channels; credentials by location only, never by value |
| Find usages | Where a Configuration Map key, map variable, code template function or channel is used, across the server |

At most 25 tool calls are made per question by default (*Max tool calls*). Raise it for broad questions across many channels.

## Explaining an error

*Explain error* (message browser, task or right-click) asks why the selected message failed. The assistant reads the message with its errors, the connector's scripts and, where needed, the filter and transformer, and answers under four headings:

- **Root cause**: one or two sentences, from the errors OIE stored
- **Where**: the connector, and the rule, step or script and the line that failed
- **Which data**: the segment and field involved, for example an empty OBX-5
- **Fix**: what to change; a script, filter or transformer fix is proposed as an action you approve

Masked fields show as `***`: the assistant can see whether such a field is filled or empty, but not its value.

![Explain error: root cause, where, which data, fix](images/explain-error.png)

## Explaining code

Right-click in a JavaScript editor and choose **Explain with AI Assistant**. It works in filter rules, transformer steps, channel and connector scripts, code templates and the global scripts.

![Explain with AI Assistant in the right-click menu of a transformer step](images/explain-code-menu.png)

- With a selection, the assistant explains the selected lines; without one, the whole step or script.
- The code is taken from the editor, so it includes unsaved edits.
- The question is filled in, not sent: add to it first, for example *why does this fail for an empty PID-3?*
- Very long code is cut off after 20,000 characters; select the part you want explained.

In the web administrator the chat opens in a dialog over the editor, so you keep your unsaved edits.

![The question filled in with the selected code, not sent yet](images/explain-code.png)

## Documenting a channel

*Document channel* asks the assistant to write documentation for a handover, an audit or an integration file: purpose, source, filter, destinations, a table of field mappings, scripts and code templates, Configuration Map keys and open points.

Save it with **Save answer**: the file gets the channel's name and holds nothing else from the conversation. Passwords and other secrets are never included.

![Channel documentation written by the assistant](images/document-channel.png)

## Writing a channel description

*Write description* proposes a few sentences for the channel's own *Description* field, which other users see in the Channels view. An existing description is improved, not thrown away. The text is proposed as the action **Update channel description**: after your approval the channel is saved as a new revision, without deploying it. Reload the channel in the editor afterwards.

![A proposed description, waiting for approval](images/approve-description.png)

## Checking channels for weak spots

*Check channel* (channel editor, Channels view) and *Check channels* (Dashboard, for the selected channels or all channels) look for common mistakes. One check covers the whole server, also with a hundred channels.

| Finding | What it means |
| --- | --- |
| **credential** | A password, token or API key typed into a script or a connector setting. Use a Configuration Map key (`$cfg('dbPassword')` or `${dbPassword}`) instead. Only the location is reported, never the value |
| **code template** | A script calls a code template function whose library is not linked to the channel, so it fails with *is not defined* |
| **no queue** | A TCP, HTTP, database, web service, SMTP, JMS or DICOM destination with its queue off: when the other system is down, messages end in ERROR instead of waiting |
| **storage** | Message storage set to *Development*, or message pruning switched off |
| **logging** | `logger.info`, `logger.debug` or `logger.trace` in a script that runs for every message |
| **disabled** | A disabled destination, filter rule or transformer step: check that this is intended |

The assistant explains each finding, most important first, and can propose a fix as an action. Queue, storage and pruning settings you change yourself in the channel editor. The check recognises common patterns, not every possible mistake.

![Check all channels: findings by priority](images/check-channels.png)

## Queues and message storage

Growing queues and a growing message database cause most slow-burning incidents. *Check queues and storage* (Dashboard, or the web AI Assistant page and command palette) reports:

- **Stuck destinations**: stopped, paused or undeployed with messages in the queue, or a queue whose oldest message waited more than an hour, with its age, send attempts and last error
- **Channels without pruning**, with the number of messages they keep and an estimate of their size
- The **database** type and size, free disk space for Derby, and whether the **Data Pruner** runs

It reads counts, dates and settings only, never message content. The assistant can propose starting or resuming a channel; pruning settings you change yourself (channel editor, *Summary* tab, *Message Pruning*).

![Check queues and storage: a stuck destination and channels without pruning](images/queues-and-storage.png)

## Find usages

Before changing or removing something, ask for example:

- *Which channels use the Configuration Map key dbHost?*
- *What breaks if I rename the code template function formatDate?*
- *Which channels send to 'Lab out'?*

The assistant answers with one search over all channels, code templates and global scripts instead of reading every channel. For a channel it finds Channel Writers that send to it, `router.routeMessage` calls and other places that name its ID. Only locations are returned, never code or values.


![Find usages of a code template function](images/find-usages.png)
