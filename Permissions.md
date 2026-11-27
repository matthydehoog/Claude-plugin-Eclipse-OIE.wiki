# Permissions

The extension adds three permissions, which you assign to roles in the RBAC extension.

| Permission | Allows |
| --- | --- |
| Use AI Assistant | Chatting (read-only tools) and reviewing outgoing data |
| Run AI Assistant actions | Approving proposed actions |
| Manage AI Assistant settings | Changing API keys, model, mask patterns and *Data on this server* (whether users may turn masking off, next release); *Test connection*; viewing spend |

A user without *Run AI Assistant actions* can chat but cannot run actions.

**Upgrading from 1.x:** before 2.0.0 the permissions were called *Use Claude Assistant*, *Run Claude Assistant actions* and *Manage Claude Assistant settings*. Your access-control extension sees the new names as new permissions, so grant the three *AI Assistant* permissions once to the roles that had the old ones, and remove the old grants.

## OIE permissions per tool

The assistant only gets what you could see or do yourself in OIE. Every tool checks your own OIE permission, via the RBAC extension when it is installed.

| Tool | OIE permission needed |
| --- | --- |
| List channels, channel statistics | View Dashboard |
| Get channel, channel scripts, check channel, find usages | View Channels |
| Search messages, get message, queues and storage | View Messages |
| Events | View Events |
| Server log | View Server Log |
| Code templates | View Code Templates |
| Global scripts | View Global Scripts |
| Configuration Map | View Configuration Map |
| Deploy / undeploy | Deploy/Undeploy Channels |
| Start / stop / pause / resume | Start/Stop Channels |
| Reset statistics | Clear Statistics |
| Reprocess message | Reprocess Messages |
| Send message | Process Messages |
| Update channel script, description, filter, transformer; create channel | Manage Channels |
| Update global script | Edit Global Scripts |

If you lack a permission, the assistant skips that tool and tells you which permission is missing. An action is checked again when you approve it. Without the RBAC extension, OIE gives every user every permission, and so does the assistant.

Users with channel restrictions cannot use the assistant, because its tools see all channels.
