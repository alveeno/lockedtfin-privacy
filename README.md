# LockedTFIn — privacy policy

This repository exists for one reason: to serve the LockedTFIn privacy policy at
a public URL, because Apple requires one for TestFlight external testing and for
App Store submission.

**It holds the policy and nothing else.** The application source is private.

- **Published at:** https://alveeno.github.io/lockedtfin-privacy/
- `index.html` — the published page. Self-contained: no fonts, scripts, or
  requests to any third party.
- `privacy-policy.md` — the source the page is generated from.

## Updating it

`privacy-policy.md` is the source of truth and also lives in the application
repository at `docs/legal/privacy-policy.md`. Edit it there, regenerate the HTML,
and copy both files here — do not hand-edit `index.html`, or the two will drift.

Change the "Last updated" date whenever the policy changes materially.
