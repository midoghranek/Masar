# Content guidelines and component states

Use short Arabic and English statements. Adopt one public glossary and test word choice with Egyptian residents. Report is the resident's submission. A verified hazard is assigned only after evidence and privacy review. Verification does not mean a hazard was fixed or that all hazards were counted.

| Concept | English | Arabic |
|---|---|---|
| Submit | Report a road hazard | بلّغ عن خطر في الطريق |
| Verified | Verified hazard | خطر تم التحقق منه |
| Location precision | Approximate location | موقع تقريبي |
| Pending private status | Waiting for review | في انتظار المراجعة |
| Receipt | Report receipt | رقم المتابعة |

Use the approved bilingual [safety strings](../11-legal-ethics/safety-messaging.md) on the reporting, help and map surfaces.

## Interaction copy and states

- **Form errors** say what to fix and retain unaffected fields. Use specific cues such as choosing an area in pilot coverage instead of “invalid input”.
- **System errors** state whether a submission was confirmed and how to retry. If server acceptance is uncertain, say so and retain the same submit intent.
- **Review status** use staff workflow only to power the public glossary. A duplicate status should state the observation was already under review without exposing the other submission.
- **Destructive staff actions** name the visible effect and capture a controlled reason before confirmation. Use emphasis when the action is hard to reverse.
- **Low coverage** show geographic boundaries and participation limitations near the data, including positive result states.
- **Research language** ban claims of avoided crashes until qualified evidence supports them. Prefer “verified hazards displayed” and “independently rechecked” to broader assurance.

Each string has locale key, context, maximum practical length, and reviewer. A release cannot use literal English fallback to silently replace missing safety copy in Arabic. Test with long translated labels and mixed Arabic, numbers and Latin road names.
