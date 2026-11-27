# UX strategy and navigation

Design for a resident on a modest mobile phone who is safely stopped and may know an area by landmark rather than formal street name. Build Arabic-first while preserving a complete English path. Test both languages using real devices and assistive technology.

| Primary destination | Content | Navigation rule |
|---|---|---|
| Home | Pilot area, purpose, current coverage, report and browse actions | Show safety scope before form entry |
| Browse hazards | List first on narrow screens, map and list toggle, category and area filters | Preserve filters in URL only if non-sensitive |
| Report | Safe-stop notice, form, review, success | Keep raw input and location out of URL and analytics |
| Safety | Approved education, project boundaries and links to authoritative services | Show review date and source for safety material |
| About | Bilingual vision, methodology, coverage, privacy and correction path | Explain governance and limitations in plain language |
| Check status | Manual receipt entry and status | Keep receipt token out of URLs and browser history |

Public header and footer share persistent language and accessibility controls. Private staff routes have a separate shell with case queue and published records. Staff screens never appear in public navigation. Contextual links may connect public map details to methodology and resource pages without making unsupported claims about immediate risk.

## Validation plan

Recruit across the selected area, including low digital literacy, motor disability and screen reader use. Test five tasks in both languages. Find current pilot coverage, find a hazard without loading a map, complete a report with GPS denied, interpret the receipt, and explain why empty results do not prove safety. Record correct completion, blocking errors, terminology misunderstandings and time to task. Include Arabic-first feedback before English polishing.
