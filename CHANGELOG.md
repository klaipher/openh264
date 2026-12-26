# openh264 (Nanogram fork) changelog

Branch `nanogram`. Base: cisco/openh264 v2.7.0 (`1bca6231`). Newest first.

## Unreleased

- Merged cisco main d6f1960c (2026-12-26): task completion is synchronized with the teardown of the encoder's task manager (78783f19), and aarch64 assembly is used in MSVC builds (d6f1960c, not ours).

- Records: `NANOGRAM-CHANGES.md` and this file.
- Encoder: subcodec sprite mode (`SEncParamExt::bSubcodecMode`, default off).
- H.264 levels 6.0, 6.1 and 6.2 in the encoder tables and the decoder SPS parser.
