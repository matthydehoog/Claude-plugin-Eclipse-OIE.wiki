# Usage and costs

Every question is billed by the AI provider per token, on the account of the API key. A question with several tool calls costs more than a single answer.

## Spend this month (Anthropic)

The *Usage* section of *Settings > AI Assistant* shows spend for the whole organization and for the workspace of the plugin's API key. It needs the optional Admin API key:

1. Sign in to the [Claude Console](https://console.anthropic.com) as an organization admin.
2. Open *Settings > Admin keys* and create a key (`sk-ant-admin01-…`).
3. Paste it in *Admin API key* and click *Save*.

Individual accounts cannot create Admin API keys.

- Amounts are in USD since the 1st of the month (UTC). They run up to about 5 minutes behind; *Refresh* fetches them again. The Console is leading.
- **Tokens this month** shows the tokens the plugin's key used: new input, input read from and written to the prompt cache, and output. A high cache share means most of each request is billed at the lower cache-read price.
- **Credit balance** is not available through any API. Click *Open Billing in Console* to see it.

## Keeping costs down

- Start from *Ask AI Assistant* in the right view, so the assistant needs fewer lookups.
- Use *New conversation* for a new topic; long histories are resent with every question.
- Lower *Effort* or pick a smaller model for routine questions.
- Prompt caching is on automatically: the system prompt, tool definitions and the conversation so far are read from the cache, so only what is new is billed at the full rate.
- Suggested questions cost nothing to show; they are fixed texts.

## Usage in the server log

Each model call writes a usage line to the OIE server log, and each question a total, for example:

```
AI Assistant usage: conversation 3fa1 question, 4 calls: input 1.204 (cache read 18.450, cache write 2.310), output 612 tokens
```
