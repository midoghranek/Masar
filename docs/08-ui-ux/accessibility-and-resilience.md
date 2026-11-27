# Accessibility, Arabic RTL and low bandwidth

**Target** WCAG 2.2 AA for public and staff critical journeys. Follow the [W3C recommendation](https://www.w3.org/TR/WCAG22/) and maintain a tracked matrix for every applicable criterion.

| Concern | Design rule | Verification |
|---|---|---|
| RTL | Set document language and direction by locale. Use CSS logical spacing and align metadata. Isolate URL, ISO date, coordinate and receipt fragments in bidirectional text. | Arabic mixed-direction strings on Android and desktop with both keyboard and touch |
| Direction | Mirror directional navigation where appropriate. Map geography and numeric time order keep their intrinsic direction. | RTL map controls, breadcrumbs, history and drawer snapshots |
| Operability | Use semantic controls, 44 CSS px primary controls, visible focus and no drag-only functionality. | Keyboard-only report and list, 200% zoom, 320 CSS px reflow |
| Meaning | Ratio at least 4.5:1 for normal text and 3:1 for large text and relevant UI boundaries. Never rely on color alone. | Token contrast check and grayscale inspection |
| Assistance | Associate labels and errors, use accessible status announcements, preserve entered data on input validation, focus error summary after failed submit. | TalkBack on Android and VoiceOver or NVDA on a second platform |
| Motion | Respect reduced-motion preferences and avoid auto-animation. | OS preference test |
| Limited data | Render useful HTML before the map bundle, load map on request, and serve text/list without tiles. Limit report input to text fields and structured data. | Simulated constrained mobile connection and blocked map assets |
| Offline | Cache only static safe shell and education assets under controlled versioning. No raw report draft or receipt persisted, no background report send. | Offline/online transitions, service worker inspection and reload test |

## Failure copy

| State | English | Arabic |
|---|---|---|
| Busy | Sending your report… | جاري إرسال بلاغك… |
| No matching records | No verified hazards match these filters. The map may not cover every hazard. | مافيش مخاطر تم التحقق منها بتطابق اختياراتك. الخريطة ممكن ما تغطيش كل المخاطر. |
| Offline | You’re offline. Your report hasn’t been sent. Keep this page open and try again when connected. | مافيش اتصال بالإنترنت. بلاغك لسه ما اتبعتش. خلّي الصفحة مفتوحة وجرب تاني لما الاتصال يرجع. |
| Missing receipt status | We couldn’t find a report with this receipt. Check it and try again. | ما قدرناش نلاقي بلاغ برقم المتابعة ده. اتأكد منه وجرب تاني. |
| Tile outage | The map couldn’t load. You can still browse the list. | الخريطة ما اتحمّلتش. تقدر تتصفح القائمة. |

Use inline skeletons that preserve the final structure. Announce network failures with an action. A stale hazardous record is never served from a browser offline store.
