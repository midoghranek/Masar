# Reporting experience and safe interaction

A report may be started only when the user is safely stopped. Do not optimize for interaction from a moving vehicle. No lock-screen prompts, haptics, timers, gamification, live incident sharing or prompts to capture additional evidence.

| Step | Input and staff outcome | Recovery |
|---|---|---|
| Safety and scope | Show local coverage and non-emergency message before any permission prompt | Continue by opening Safety or Browse without starting a report |
| Location | Select approved named segment or map point. Geolocation is opt-in and delayed until a deliberate user action. | Denied permission leads to manual input. Map error leads to the named-segment picker. Show recognizable road and area names and ambiguous choices. |
| Describe | Structured category and observation date and time, with optional note up to 500 Unicode code points | Show count limit and warn before sending personal or incident details. Invalid category or time raises an inline error. |
| Review | Show entered category, observation time, location and optional note, with precision and privacy explanation | Edit individual sections without losing the rest of the input |
| Submit | Send once using per-attempt idempotency, announce progress, wait for server acceptance | Retry with same key after timeout. Changed content requires a new intent. Keep input in the current tab only. |
| Receipt | Show receipt and save/copy action. Explain review is asynchronous. | User can restore only status and withdrawal access with receipt. If lost, provide the public privacy contact route without promising recovery. |

## Content and data limits

Keep generic categories and structured metadata as the source of display fields. Warn against names, plate numbers, phone numbers and accounts of injuries in the optional note. The review screen must clearly state that exact submitted location is staff-only and that public hazards display at approximate segment precision. Hold submitted content privately for moderation. Never expose notes in confirmation emails, query parameters, system notifications or telemetry.

## Protected status

Status requests send the receipt in the body of `POST /api/v1/report-status`. Withdrawal uses `POST /api/v1/report-withdrawal`. Status responses are private and include only the report's coarse state. Confirm withdrawal separately before sending the same receipt in its request body. No inline staff note, identified location, duplicate target or associated record appears on this screen.
