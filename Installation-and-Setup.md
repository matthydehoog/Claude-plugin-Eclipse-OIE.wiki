# Installation and setup

## Requirements

| Item | Requirement |
| --- | --- |
| OIE server | Open Integration Engine 4.6.0 or later |
| Network | The OIE server can reach the AI provider, for example `https://api.anthropic.com` (or a gateway, see [[Troubleshooting]]) |
| API key | For Claude: a key from the [Claude Console](https://console.anthropic.com) with credits or billing set up. For OpenAI or Mistral: a key from that provider. A local server may need none |
| Admin API key (optional) | Only to show spend; Anthropic organization admins only |
| Web administrator (optional) | The **Web Support** (`websupport`) extension on the engine |
| OIE user | The AI Assistant permissions (see [[Permissions]]) |

The Administrator workstation needs no internet access. All calls to the AI provider go from the OIE server.

## Installing

Download `claude-assistant-<version>.zip` from the [releases page](https://github.com/matthydehoog/Claude-plugin-Eclipse-OIE/releases).

1. In the Administrator, open *Settings > Extensions* and click *Install Extension*. Select the zip.
   (Or unzip it into `<OIE_HOME>/extensions/`.)
2. Restart the OIE service.
3. Check that `extensions/claude-assistant/lib/` contains the engine jars.
4. Log in to the Administrator again. *AI Assistant* now appears under *Other* in the left menu.

Each release lists the SHA-256 checksum of its zip. Compare it before installing on a production server.

**Upgrading:** install the new zip the same way and restart the service. Settings and API keys are kept.

**Upgrading from 1.x:** the permissions were renamed in 2.0.0. Grant the new *AI Assistant* permissions once (see [[Permissions]]).

### Administrator launchers

Since 2.0.0 the plugin's jars are signed with a self-signed X Connections code-signing certificate.

- **The Open Integration Engine launcher and the BridgeLink launcher** don't check jar signatures and load the plugin as it is. We advise using one of these.
- **The Mirth Connect Administrator Launcher (MCAL)** only trusts NextGen's certificates and those of a public certificate authority. It refuses the plugin with:

  ```
  Error verifying entry "META-INF/MANIFEST.MF" in JAR file claude-assistant-client.jar
  ```

  To use MCAL anyway, add this line to `launcher.vmoptions` in the MCAL folder (by default `C:\Program Files\Mirth Connect Administrator Launcher`; editing it needs administrator rights) and restart MCAL:

  ```
  -Dallow-self-signed
  ```

  Starting MCAL with `--allow-self-signed` (or `-k`) does the same. MCAL then accepts any self-signed jar from any server, so only do this on machines that connect to servers you trust. Versions before 2.0.0 are unsigned and fail in MCAL even with this option.

## First-time setup

Open *Settings > AI Assistant*, enter the API key and click *Save*. That is all you need to start chatting.

The key is stored encrypted on the server and never sent back to the Administrator. After saving, the field empties and the line below it shows *Set: sk-ant-…xxxx* (*Set: (not shown)* for a short key, such as a local server's). An empty field on reopening is normal.

To delete the stored key, tick *Remove the API key* and click *Save*. After changing the provider or the API base URL, enter the key again: a stored key is never sent to a different provider.

To get an Anthropic key, sign in at [console.anthropic.com](https://console.anthropic.com), open *API keys* and click *Create key*. Copy it straight away: the Console shows it only once.

### Settings

| Setting | Default | What it does |
| --- | --- | --- |
| Provider | Anthropic (Claude) | Or *OpenAI-compatible*, or *Mistral* (see below) |
| API base URL | none | Only for an OpenAI-compatible provider, for example `https://api.openai.com/v1` or `http://ollama-host:11434/v1` |
| API mode | Chat Completions | Only for *OpenAI-compatible*: *Responses* if your model or server requires the Responses API (see below). Mistral always uses Chat Completions |
| API key | none | The provider's key; empty for a local server without one |
| Model | `claude-opus-5` | The model that answers. The list shows the models your key can use, newest first; you can also type a model ID |
| Effort | `high` | How hard the assistant thinks; lower is faster and cheaper (Anthropic only) |
| Max tool calls | 25 | Lookups the assistant may do for one question |
| Response language | Automatic | *Automatic* answers in the language of the question; a fixed language always answers in that language |
| Review before sending | Message content, logs and events | Which outgoing data you see, can edit and must approve first (see [Privacy and masking](Privacy-and-Masking)) |
| Data on this server | Production data only | *Test data only*, *Mixed data* or *Production data only*: whether users may turn masking off (see [Privacy and masking](Privacy-and-Masking)). Settings shows a warning while *Test data only* is selected |
| Mask patterns | none | Extra regular expressions to mask, on top of the built-in rules |
| Keep conversations | 0 days | Days a conversation is saved on the server, so it can be continued after a restart; 0 = not saved |
| Admin API key | none | Optional, only for the spend figures (see [Usage and costs](Usage-and-Costs)) |

### The model list

Once an API key is saved, the server asks the provider which models the key can use and keeps that list for a day; *Refresh list* asks again. New models therefore appear without a new plugin version. The line below the field says where the list comes from:

- *N models from Anthropic, updated …*: the current list.
- A message and *a fixed list is shown*: the provider could not be asked (no key yet, no internet, a rejected key).
- An orange warning: the saved model is no longer in the provider's list and may have been retired. Choose another model.

### Other providers

**OpenAI-compatible** (OpenAI, Ollama, vLLM, …): set *Provider* to *OpenAI-compatible*, enter the *API base URL* and, if needed, the key, click *Save*, then *Refresh list* and choose a **chat model that supports tool calling**. The list can also hold embedding, image or audio models that cannot answer questions.

**API mode** (from 2.3.0): *Chat Completions* (the default) or *Responses*. Some reasoning models, such as OpenAI's `gpt-6.2-sol`, refuse tools on Chat Completions with an error that mentions `/v1/responses`; choose *Responses* for them. Save before *Test connection*: the chat and the test use the saved mode. Responses requests are sent with `store: false`, so OpenAI does not keep the conversation. Changing the mode starts a new model context for existing conversations.

**Mistral:** set *Provider* to *Mistral*. The base URL is filled in (`https://api.mistral.ai/v1`). Enter a key from console.mistral.ai, *Save*, *Refresh list*, and choose a model with tool calling, such as `mistral-large-latest`.

With another provider, masking, review before sending, approvals and permissions work as with Claude, but the masked data goes to that provider, so check that this is allowed. *Effort* and spend only apply to Anthropic, answers appear at once instead of streaming, and a conversation saved with one provider continues with the other without its earlier context.

### Test connection

*Test connection*, below the model, checks the **saved** settings in a few seconds, so a wrong key, URL or model shows up before the first question. It sends only a fixed test prompt, no OIE data. The result has three lines, each with ✔ (passed), ✘ (failed), ! (could not be confirmed) or – (not checked):

- **Reachable**: the provider answers. If not, check the URL, the firewall and the proxy of the OIE server.
- **Key accepted**: the provider accepts the key, and the account has credit or quota.
- **Model**: the model exists and called the test tool, so it supports tool calling, which the assistant needs.

A failed test is also logged in *Dashboard > Server Log*. The test needs *Manage AI Assistant settings* and costs a few tokens at a paid provider.

![Settings > AI Assistant in the web administrator](images/settings.png)
