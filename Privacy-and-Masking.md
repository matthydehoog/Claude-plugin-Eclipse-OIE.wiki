# Privacy and masking

Everything sent to the AI provider passes through a masker first: your questions, the context, message content, logs, errors and channel configuration. Masking cannot be switched off.

> Masking is a safety net, not anonymisation. Send real patient data only with a legal basis and a data processing agreement with the AI provider.

## Masked by default

- **HL7 v2 PID** fields 2–7, 9, 11, 13, 14, 18–21, 23 and 29 (identifiers, name, date of birth, address, phone, account number, SSN, driver's licence, mother's ID, birthplace, date of death)
- **HL7 v2 PV1** fields 7–9, 17, 19 and 50 (doctors and visit number)
- Whole **NK1, GT1, IN1, IN2 and MRG** segments (next of kin, guarantor, insurance, merged patient IDs), except the set ID
- **NTE** comments from NTE-3 onwards
- Every **HL7 text value longer than 30 characters**, in any segment: free-text notes, report text, base64 documents such as a PDF in OBX-5
- **FHIR** (JSON and XML): names, identifiers, telecom, address, birth date, photo, contacts and personal extensions in Patient, RelatedPerson, Person and Practitioner; in every resource the identifier values, reference displays, the narrative and XML comments. Codes and structure stay readable
- **GDT** patient fields 3000–3107
- **EDIFACT** health messages (MEDLAB, MEDSPE, MEDVRY, MEDEUR, MEDRPT, …): patient and doctor names, numbers, addresses, birth dates and letter text; segment tags, qualifiers and results stay readable
- 9-digit numbers that pass the eleven-test (**Dutch BSN**)
- **Credentials** in channel configuration: elements named like password, passphrase, secret, token or apiKey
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

## Review before sending

Before message content, log lines or events go to the AI model, a dialog shows exactly what would be sent, after masking. Nothing leaves the server until you decide.

- **Send to the AI model** sends the text as shown, including your edits. Edited text is masked again.
- **Don't send**, or closing the dialog, withholds it. The assistant continues without it.
- No decision within 15 minutes counts as *Don't send*.

| Option (*Settings > AI Assistant > Review before sending*) | What you review |
| --- | --- |
| Message content, logs and events (default) | Message search results, message details, server log and events |
| Everything, including my question | Your question and every tool result |
| Off | Nothing; data is sent after masking without a dialog |

## What is never sent or stored

- Configuration Map **values**: the assistant only sees the keys.
- Passwords and other secrets in channel settings: hidden in the channel overview and documentation.
- The content of reviewed data is not written to the audit log.
- Saved conversations hold only what was sent, so masked data.
