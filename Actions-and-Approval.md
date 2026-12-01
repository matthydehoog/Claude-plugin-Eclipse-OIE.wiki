# Actions and approval

The assistant can propose changes, but each one waits for your approval in a dialog. Nothing changes until you click **Run**.

```mermaid
flowchart LR
  A[The assistant proposes an action] --> B{Approval dialog}
  B -->|Run| C[Action executes]
  B -->|Reject or close| D[Nothing changes]
  B -->|No answer in 15 min| D
  C --> E[Audit log entry]
```

Closing the dialog counts as *Reject*, and the assistant is told the action was refused.

## Actions

| Action | Effect |
| --- | --- |
| Deploy / undeploy channel | Deploys (or redeploys) or undeploys a channel |
| Start / stop / pause / resume channel | Changes the state of a deployed channel |
| Reset statistics | Sets a channel's counters to zero |
| Reprocess message | Runs an existing message through the channel again |
| Send message | Sends a raw message to a deployed channel, for example to test a fix |
| Update channel script | Replaces a deploy, undeploy, pre/postprocessor script, JavaScript filter rule or transformer step |
| Update global script | Replaces a global deploy, undeploy, preprocessor or postprocessor script |
| Update channel description | Replaces the *Description* field of a channel |
| Change filter | Adds, changes, removes or reorders the filter rules of a connector, of any type |
| Change transformer | The same for transformer steps (Mapper, Message Builder, JavaScript, XSLT, …) or a response transformer |
| Create channel | Creates a new channel from a description, or a copy of an existing channel with changes |

**Saved, not deployed.** Script, filter, transformer and description changes save the channel as a new revision but do not deploy it. Deploy separately when you are ready. If someone changed the channel in the meantime, nothing is saved. Settings outside the change (enabled, pruning, tags) stay as they are.

**New channels** are created disabled and not deployed, with a new ID. Passwords and other credentials are always left empty: fill them in in the channel editor, then enable and deploy.

The assistant prefers Mapper, Message Builder and Rule Builder elements where they fit, so you can edit them later without code.

## What the dialog shows

The dialog shows the proposed change exactly as it will be saved, without masking, so you see all the code you approve.

**Changes**. For a script, filter or transformer change the dialog opens on a diff of the current and the new code: removed lines in red (`-`), added lines in green (`+`), and three unchanged lines around each change. Each `@@ line N @@` header gives the line number in the new script. A filter or transformer change shows a diff per rule or step that is new, changed or removed. **Full details** shows everything: the current and the new script, or both lists of rules or steps, with the JavaScript OIE generates for every new or changed element.

![The approval dialog on Changes: a diff of a transformer step](images/approve-change.png)

![The approval dialog on Full details: the current and the new script](images/approve-full-details.png)

**Compile check**. Before the dialog opens, every new or changed script is compiled with OIE's own JavaScript engine (Rhino) and language version, as OIE does when it deploys. Nothing is run. AI models sometimes write modern JavaScript that Rhino does not accept, such as classes, `async`/`await` or `?.`. The assistant then gets the error and corrects its proposal first. If the corrected version still does not compile, the dialog shows a **WARNING** with the compile error.

**After Run**, the chat shows the result on a green *Done* line, and the assistant continues from there.

![The result of an approved action in the chat](images/action-done.png)

## Audit

Every executed action is logged under *Events* as `AI Assistant: <action>`, in the name of the user who approved it.

Every time message data, log lines or events are sent to the AI provider, *Events* also gets `AI Assistant: data sent to Anthropic` (or to the provider's host), with the user, IP address, tool, channel, message IDs and whether the data was reviewed or edited. The content itself is never logged.
