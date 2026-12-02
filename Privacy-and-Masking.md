# Privacy and masking

Everything sent to the AI provider passes through a masker first: your questions, the context, message content, logs, errors and channel configuration. Masking is always on, unless an administrator marks the server as holding test data (see [Turning masking off for test data](#turning-masking-off-for-test-data)).

> Masking is a safety net, not anonymisation. Send real patient data only with a legal basis and a data processing agreement with the AI provider.

## Masked by default

- **HL7 v2 PID** fields 2–7, 9, 11, 13, 14, 18–21, 23 and 29 (identifiers, name, date of birth, address, phone, account number, SSN, driver's licence, mother's ID, birthplace, date of death)
- **HL7 v2 PV1** fields 7–9, 17, 19 and 50 (doctors and visit number)
- Whole **NK1, GT1, IN1, IN2 and MRG** segments (next of kin, guarantor, insurance, merged patient IDs), except the set ID
- **NTE** comments from NTE-3 onwards
- Every **HL7 text value longer than 30 characters**, in any segment: free-text notes, report text, base64 documents such as a PDF in OBX-5
- The HL7 rules also apply with **another field separator** than `|`, as declared in the message's MSH segment
- **FHIR** (JSON and XML): names, identifiers, telecom, address, birth date, photo, contacts and personal extensions in Patient, RelatedPerson, Person and Practitioner, and their own id and deceasedDateTime; in every resource the identifier and masterIdentifier values, reference displays, the id in a reference or fullUrl to one of those resources (`Patient/***`), the narrative and XML comments. Codes, structure and references to other resources (`Organization/1`) stay readable
- **GDT** patient fields 3000–3107
- **EDIFACT** health messages (MEDLAB, MEDSPE, MEDVRY, MEDEUR, MEDRPT, …): patient and doctor names, numbers, addresses, birth dates and letter text; segment tags, qualifiers and results stay readable
- 9-digit numbers that pass the eleven-test (**Dutch BSN**)
- **HL7 and FHIR written in a string** in a script or in JSON, also with escaped separators (`\r`) or built line by line (`"PID|..." +`), masked like the message itself
- **Credentials**, everywhere and also when masking is off: elements named like password, passphrase, secret, token or apiKey; the password in a URL (`sftp://user:***@host`) or connection string; `Basic` and `Bearer` values and API key headers; and in scripts a string assigned to or passed as a password, token or similar (`var password = '***'`). A `${placeholder}` or `$cfg('dbPassword')` stays visible
- **Map values**: the values in a message's channel, connector, source and response maps and its custom metadata, because scripts often copy patient data there (for example PID-3 into `channelMap` as `mrn`). The keys stay readable, as do `true`, `false` and a response's status
- **Sent content**: the values OIE filled into a destination's settings from `${variables}`, such as a patient number in an HTTP Sender URL (`.../patients/***?name=***`). The fixed text stays readable
- Your own regular expressions under *Settings > AI Assistant > Mask patterns*

The HL7 rules apply to raw messages and to OIE's XML form. The 30-character check applies per component, so short coded values stay readable and the assistant can still debug the message:

```
before: OBX|1|ED|PDF^Report^L||^AP^PDF^Base64^JVBERi0xLjQKJcfsj6IK...||||||F
after:  OBX|1|ED|PDF^Report^L||^AP^PDF^Base64^***||||||F

before: NTE|1|L|Patient called, see Dr. Jansen
after:  NTE|1|L|***

unchanged: OBX|3|NM|12345-6^Glucose^LN||5.4|mmol/L|||||F
```

Add a mask pattern for any identifier the defaults miss, such as a hospital patient number format.

## Turning masking off for test data

On a test server, masking can hide exactly the values you are debugging. *Settings > AI Assistant > Data on this server* decides whether users may turn it off:

| Data on this server | *Mask data* checkbox at the top of the chat window |
| --- | --- |
| Production data only (default) | Not shown: everything is always masked |
| Mixed data | Shown. You can turn masking off, but every new or continued conversation starts masked again |
| Test data only | Shown. You can turn masking off, and your choice is kept for new conversations while the Administrator is open |

Settings shows a warning while *Test data only* is selected: choose it only when the server holds no real patient data.

With the checkbox off, the question and the data the assistant looks up are sent unmasked. The chat shows *Masking is off for this question*, and the audit event "AI Assistant: data sent to …" records `masked: no`. Credentials stay hidden either way. The server checks the setting for every question, so with *Production data only* nothing is ever sent unmasked, whatever a client asks. Saved conversations and exports contain the unmasked data of such questions.

## Does masking affect the answers?

Yes, but for most integration questions only a little: masking was designed to keep what the assistant needs to debug.

**What stays visible.** The structure of a message (segments, fields, delimiters, encoding, whether a field is filled or empty: the assistant sees *that* PID-3 is filled, not its value); codes and short values (message type and event, statuses, OBX codes, units, results, anything up to 30 characters); and the channel itself (scripts, filters, transformers, connectors, errors and stack traces; only credentials and map values are hidden). Questions such as *Why does this message fail?*, *Which channels have errors?* or *Explain this transformer* get the same answer with or without masking.

**Where masking costs quality:**

- **Errors in a masked value.** When the problem is a malformed birth date, a wrong identifier format, a name component in the wrong place or a strange character in an address, the assistant only sees `***`. It can say *where* the problem probably is, not *what* is wrong.
- **Long text.** Report text, notes, NTE comments and base64 documents (over 30 characters) are hidden, so the assistant cannot check, for example, a truncated PDF in OBX-5 or an encoding problem in free text.
- **Map values.** The assistant sees that `channelMap.mrn` exists, not its value, so *why does this variable have the wrong value?* becomes guesswork.
- **Comparing messages.** *Is this the same patient as in message 1234?* or following one identifier through several channels does not work: every masked value looks the same.
- **Over-masking.** The BSN eleven-test and your own mask patterns can also hit numbers that are not personal, such as an order number that happens to pass the eleven-test.
- **Scripts written from examples.** When the assistant uses a masked value as an example, `***` can end up in a script. The approval dialog warns you when a proposal contains `***`.

**In practice:**

- **Production data:** keep masking on. Most questions work well; for a problem in one field, describe the value yourself in your question (for example *PID-7 contains 19800231*), as far as that is allowed in your organization.
- **Test data:** turning masking off (see [Turning masking off for test data](#turning-masking-off-for-test-data)) gives the best answers for problems with values, formats and mappings.
- **Mixed data:** turn masking off only in the conversation that needs it; a new conversation starts masked again.

The assistant is told which fields are masked, so it does not guess hidden values; it usually says when it cannot check something because of masking.

## Review before sending

Before message content, log lines or events go to the AI model, a dialog shows exactly what would be sent, after masking. Nothing leaves the server until you decide.

- **Send to the AI model** sends the text as shown, including your edits. Edited text is masked again.
- **Don't send**, or closing the dialog, withholds it. The assistant continues without it.
- No decision within 15 minutes counts as *Don't send*.
- **Search** (from 2.3.0): type in the search field above the text to find, for example, a name or number before you send. Every match is highlighted in yellow and the current one in orange. Enter or F3 goes to the next match, Shift+Enter or Shift+F3 to the previous one, and Ctrl+F in the text jumps to the search field. The cursor stays in the search field, so pressing Enter never changes the text.

| Option (*Settings > AI Assistant > Review before sending*) | What you review |
| --- | --- |
| Message content, logs and events (default) | Message search results, message details, server log and events |
| Everything, including my question | Your question and every tool result |
| Off | Nothing; data is sent after masking without a dialog |

## What is never sent or stored

- Configuration Map **values**: the assistant only sees the keys.
- Passwords and other secrets in channel settings: hidden in the channel overview and documentation.
- The content of reviewed data is not written to the audit log.
- Saved conversations hold only what was sent, so masked data (except questions sent with masking off on a test or mixed-data server).
