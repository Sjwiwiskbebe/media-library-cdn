# Animated profile backgrounds

This directory contains the 44 animated WebP profile backgrounds used by Sylvia.

- `manifest.json` records each file's byte size, SHA-256, and pinned public CDN URL.
- Sylvia uses the pinned `cdn_url` values from the manifest for shop and inventory previews.
- The profile renderer fetches only the equipped WebP on demand to composite the trainer frame and account details. It does not use the legacy local GIF pack as a fallback.

The files are pinned to the media commit recorded in each `cdn_url`; do not change or remove them without updating Sylvia's `assets/profile/backgrounds.json` catalogue.
