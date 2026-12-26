# Nanogram changes to cisco/openh264

Branch `nanogram` = cisco/openh264 `v2.7.0` (`1bca6231`), main merged up to `d6f1960c` (2026-12-26), plus two commits. Both are the delta the Nanogram iOS app
carried in its vendored copy (`third-party/openh264`, commit 466d8350 of the iOS repository); iOS, macOS and Android
now build the same source from this branch.

| Commit | Change | Effect |
| --- | --- | --- |
| `2acdc423` | H.264 levels 6.0, 6.1 and 6.2 | `LEVEL_6_0`, `LEVEL_6_1` and `LEVEL_6_2` in `codec_app_def.h` (60, 61, 62); level limit rows in `common_tables.cpp`; `LEVEL_NUMBER` is 20; the decoder accepts level_idc 60, 61 and 62 in the SPS parser. Streams at the old levels behave as before. |
| `3583f617` | Subcodec sprite mode | New `bool bSubcodecMode` at the END of `SEncParamExt` (default false, so the struct layout only grows at the tail). When set: motion vectors are capped at 16 pixels, intra 4x4 is off, P-frame sub-partitions are off, padding reconstruction is overridden, `log2_max_frame_num` is 4 and the SPS uses picture order count type 0. With the flag off the encoder output is unchanged. |

## ABI note

`SEncParamExt` gains one trailing field. Code that fills the struct through `GetDefaultParams` (as the Nanogram call
code does) is unaffected; code that builds the struct by hand and passes it to a library built from this branch must
be compiled against this branch's `codec_app_def.h`.

## Upstream status

Neither change is submitted upstream. The branch is rebased onto the next official tag at the Telegram release sync.
