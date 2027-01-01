# FrameDelivery v0.1.0

A read-only delivery-spec checker. Compare measurable media properties against an explicit JSON contract supplied by the user or receiving client. No conversion, editing or platform uploads. There are no built-in platform compliance claims.

## Run

Python 3.10+ and FFmpeg's `ffprobe` on PATH are required. Install FFmpeg separately; optional audio loudness measurement also requires the `ffmpeg` executable. From this source directory:

```
python -m framedelivery master.mov --spec example_spec.json
python -m framedelivery master.mov --spec example_spec.json --report review.json
python -m framedelivery master.mov --spec example_spec.json --format csv --report review.csv
python -m unittest discover -s tests -v
```

Reports default to stdout; a specified report file is created exclusively, never overwritten. The media and spec are never written. Local regular files only. The subprocesses use only local file/pipe protocols. `--timeout` sets a per-probe/analysis timeout (default 120 seconds); `--ffprobe` and `--ffmpeg` select executables.

## Contract

All requirements are optional individually, but the JSON must be a nonempty object with recognized keys only. Unknown keys, duplicated JSON keys, invalid values, reversed bounds, negative lengths/bitrates, and nonfinite bounds are rejected.

| Key | What is compared |
| --- | --- |
| width, height | Coded display raster from ffprobe stream width/height, not presentation rotation |
| display_aspect | Exact rational derived from raster and declared sample aspect; reported DAR must agree |
| fps | Exact rational **reported average frame rate**, not frame-level CFR/cadence validation |
| container_token | Exact membership in ffprobe format-name token list; e.g. mov belongs to MOV/MP4 family, does not distinguish actual subtype |
| video_codec, audio_codec | Exact codec-name tokens |
| video_stream_count, audio_stream_count | Count of non-cover-art video/audio streams, including zero if explicitly required |
| pixel_format | Exact video pixel-format token |
| audio_sample_rate, audio_channels | Positive integer metadata |
| color_space, color_transfer, color_primaries, color_range | Exact reported metadata tokens (e.g. bt709, tv); not proof of correct appearance or color processing |
| duration_seconds | Container-reported duration in seconds |
| container_bitrate_bps, video_bitrate_bps, audio_bitrate_bps | ffprobe reported average bitrate in bits/second; not instantaneous/peak bitrate |
| integrated_lufs | Optional FFmpeg loudnorm input integrated LUFS measurement of single unambiguous audio stream, not true peak or broadcast certification |

For ratios use positive strings, e.g. `"24000/1001"`, `"16:9"` (equivalent ratios compare exactly). Numeric bounds use inclusive JSON `{"min": 1, "max": 2}`; either bound may be omitted. Token values are case-sensitive. Stream-specific checks require exactly one stream of the relevant type, excluding attached video cover art. Multiple tracks produce HOLD instead of an arbitrary selection. To specify absence use stream-count requirements.

`example_spec.json` is illustrative only; replace its contents with the customer's actual documented delivery requirements. Never present it as an official WhatsApp, YouTube, cinema or broadcast preset.

## Decisions

- PASS (exit 0): every explicitly supplied supported field matches.
- FAIL (exit 1): at least one measured requirement does not match, even if some other fields are unknown.
- HOLD (exit 2): no measured mismatch, but a measurement is missing/ambiguous/invalid or media analysis failed. Invalid request or report overwrite is an error with exit 2.
- Silence or below-meter-floor loudness returns HOLD, not a fabricated LUFS value.
- If source stat identity changes during analysis, all measurements are invalidated (HOLD).

The report includes the field, expected value, measured value, decision and explanation. No codec profile/level, caption completeness, pixel-integrity, artistic quality, sync, embedded rotations, full-decode errors, cadence/PTS verification, peak bitrate, or true-peak checks are implied by PASS. Metadata may be inaccurate; use further technical and visual QC as needed. No guarantee of acceptance by any third-party platform. The tool is not a transcoder or digital cinema validator.

## Verification

Synthetic real FFmpeg fixtures and CLI tests run locally on Linux. Windows/Linux GitHub Actions configuration is included, not a claim that hosted CI or Windows hardware tests have run. See TEST_RESULTS.md.
