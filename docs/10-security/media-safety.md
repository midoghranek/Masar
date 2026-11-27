# Media processing and image anonymization

**Decision for MVP.** Reject media fields, multipart body and attachment URLs. Avoid accidentally enabling a public upload bucket through a platform default. Text report moderation handles accidentally submitted identifiers. Report interfaces must never request that a driver take a picture, film a hazard, stop unsafely or approach a collision.

**Later, only after gates.** Legal and privacy teams approve capture, licensing, transfer, retention and subject-rights rules. Establish that media adds verification value over existing methods. Start with still images only from safe, lawful positions. Threat-model original links, content preview and worker execution; disable public media until human-review capacity is demonstrated.

```mermaid
flowchart TD
  I["Approved upload intent"] --> Q["Encrypted private quarantine"]
  Q --> D["Bounded decode and metadata removal"]
  D --> M["Redact faces, plates and identifying details"]
  M --> H{"Independent human check"}
  H -->|Approved| E["Publish reviewed derivative if needed"]
  H -->|Fails or uncertain| X["Suppress and expire"]
  E --> R["Revocation and cache purge"]
```

- Verify MIME and decoded type, limit pixels and file size, disallow SVG and active formats, strip EXIF, embedded thumbnails and all location/device metadata through re-encoding. Process inside a sandboxed worker with minimal access.
- Mask plates and faces including reflections, plus signage near a private home, recognizable clothing or injury, children and unique landmarks where identification is plausible. Remove embedded previews. No worker guesses author consent or publication rights.
- Use a separate private object store, opaque IDs and short-lived restricted staff access. Encrypt originals and delete at preapproved expiry. Never supply reviewer endpoints or originals to browsers in public paths.
- Review derivative content at intended render resolution and via downloadable bytes. Programmatic detectors may be assessed later, but cannot be the release authority. Uncertain content stays suppressed. A new version requires a new review.
- Test renaming of unsupported formats, misleading MIME, synthetic plate/face fixtures, isolated worker failures and deletion across originals, thumbnails, CDN and restores.

See [legal review](../11-legal-ethics/egypt-legal-review.md) and [publishing](../11-legal-ethics/publishing.md).
