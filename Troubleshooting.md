# Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| *AI Assistant* missing under *Other* | Extension not loaded or service not restarted | Check *Settings > Extensions*, restart the OIE service, log in again |
| MCAL: *Error verifying entry "META-INF/MANIFEST.MF"* | MCAL refuses self-signed jars | Use the OIE or BridgeLink launcher, or see [Administrator launchers](Installation-and-Setup#administrator-launchers) |
| API key field is empty after *Save* | By design: the key is never sent back | Check the line *Set: sk-ant-…xxxx* (or *Set: (not shown)* for a short key) below the field |
| Not sure the provider, key or model are right | Settings not tested yet | Save, then click *Test connection* |
| *Cannot reach the Anthropic API* | No internet, firewall or proxy on the OIE server | Allow `api.anthropic.com`, or set `oie.claude.baseUrl` (see below) |
| Authentication error | Wrong, revoked or expired API key | Create a new key and save it |
| Error about credits or billing | No credit left on the account | Add credits under Billing in the Console |
| The model *does not support tool calling* | The model cannot call tools (common with small local models) | Choose a model with tool calling, for example a recent Llama, Qwen or Mistral model on Ollama |
| *Function tools with reasoning_effort are not supported … use /v1/responses* | A reasoning model on Chat Completions | Set *API mode* to *Responses* (2.3.0 or later), save and test the connection |
| A question with a long script or message ends with *StackOverflowError* | Masking crashed on a quoted string of about 5,000 characters or more (2.2.1); nothing was sent | Update to 2.3.0 |
| *No context* in the chat header | Opened from *Other*, not from a view | Normal; use *Ask AI Assistant* in a view for a specific item |
| Answers in the wrong language | *Response language* is *Automatic* | Pick a fixed language in *Settings > AI Assistant* |
| The assistant doesn't see my latest change | The channel editor has unsaved changes | Save the channel, then ask again |
| *Run* is refused | Missing *Run AI Assistant actions* | Ask an administrator to add it to your role |
| "Skipped …: you do not have the OIE permission" | Your role lacks the OIE permission for that tool | See [[Permissions]] |
| Spend lower than the Console | Today's costs not reported yet | Wait, or use the Console's Billing page |
| No AI Assistant items in the Ctrl+K search | Web admin bug before the Dashboard has loaded | Open the Dashboard first |
| Answer stops with tool-call limit reached | The question needs more lookups than *Max tool calls* | Narrow the question or raise the limit |
| Notes, report text or a code show as `***` | Masking by design | Normal; ask about structure and codes, or read the text yourself in the message browser |

For anything else, look in *Dashboard > Server Log* for lines starting with `AI Assistant`.

## No internet

Without internet only the assistant stops. Channels, message processing and both Administrators keep working, and the plugin makes no connections at startup or in the background.

A question then ends with *Cannot reach the Anthropic API from the OIE server (…)*, naming the cause, such as `UnknownHostException` or `Connect timed out`. The conversation is kept, so ask again when the connection is back. Connecting times out after 10 seconds and is tried three times; an answer itself may take up to 10 minutes.

## Behind a gateway or proxy

Add this line to `conf/custom.vmoptions` and restart the service:

```
-Doie.claude.baseUrl=https://gateway.example/anthropic
```

## Known limitations

- Without *Keep conversations*, a service restart or 4 idle hours clears a conversation; export it first to keep it.
- The assistant sees only saved channel versions, not unsaved edits in the editor.
- Configuration Map values are never readable, only the keys.
- Users with channel restrictions cannot use the assistant.
- Script changes are saved, not deployed; deploying is a separate approved action.
- The web Global Scripts view has no *Ask AI Assistant*; use the button on the AI Assistant page.
- The credit balance cannot be shown in OIE; use the Console.
- The assistant can be wrong. Check its conclusions and proposed changes before you click *Run*.

Still stuck? Open an [issue](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/issues).
