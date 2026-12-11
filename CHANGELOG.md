# Changelog

## v1.0 (2026-12-11)
Initial release for Bohrium Period 2, challenge-c6011c12
（科研绘图·系列图的素材与风格统一）.

- Locked-token workflow: inventory -> style_spec.json (extracted from
  reference SVGs or transcribed from a brief) -> asset_mapping.json with
  exact designated-object counts -> per-figure briefs -> production via
  verbatim prompt blocks (image model), deterministic SVG restyling, or
  matplotlib-equivalent plotting -> mechanical consistency audit + visual
  checklist -> result.json assembled from actual artifacts.
- Scripts (stdlib only): inventory, style_tokens (extract/validate/
  prompt/mpl), apply_style (with hard text/element preservation check),
  check_consistency (palette/font/tiers/panel sequence/canvas, CVD +
  grayscale screening, asset counts), assemble_result, preflight,
  make_sample_series.
- Validated on an author-made 3-figure sample in clashing styles:
  consistency audit FAIL (7 fails, 10 warnings) before restyling,
  0 fails after (2 documented accessibility warnings); token extraction
  round-trip recovers the locked palette/font/tiers.
