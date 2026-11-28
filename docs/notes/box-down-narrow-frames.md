# Thumbnail box downscale on narrow frames (2026-11-28)

`box_down` in `crates/greycard-engine/src/worker/thumbs.rs` computed
the downscale factor from the long edge (`pw.max(ph).div_ceil(size).max(1)`)
and clamped the output dimensions to at least one pixel
(`((pw / factor).max(1), (ph / factor).max(1))`), while its inner loop
still stepped over a full `factor` by `factor` box and divided by
`factor * factor`.

On any frame narrower than `factor` on one side — for example a
4000×10 stitched panorama thumbnailed at `size = 170` (`factor = 24`)
— the short-axis loop stepped past the image bounds and panicked on
the slice index, taking down the thumbnail worker thread. A tall
narrow frame (10×4000) walked across adjacent rows and panicked on the
last row. The raw-develop fallback in `thumbnail` had the mirror
problem: it did not clamp `(w, h)` to at least one, so a narrow raw
without a preview returned a zero-height or zero-width empty
thumbnail.

**Clamped boxes, actual counts, sequential scans.** Both `box_down`
and the raw fallback (extracted as `thumbnail_of_working`) now:

- Clamp the horizontal box width to `box_w = factor.min(pw)` and the
  vertical band end to `y0.saturating_add(factor).min(ph)`, dividing
  each box sum by the actual sample count `(y1 - y0) * box_w` so
  narrow frames keep their true brightness.
- Guard zero dimensions, truncated buffers, and `size == 0` (plus a
  zero-dimension short-circuit in `turned_rgb8` before calling
  `orient`, whose `par_chunks_mut` expects a non-zero row width).
- Accumulate each output band in row-major order into a single
  scanline buffer (`row_sums`) using `chunks_exact` and `as_chunks`,
  reading each source scanline once sequentially without per-pixel
  bounds checks while preserving the exact summation order and
  byte-for-byte output on every ordinary frame.
- Widen `u8::Sum` to `u64` (matching `u16`) so extreme factors cannot
  overflow the accumulator.

`THUMB_RECIPE` is unchanged: every ordinary frame produces the exact
same bytes as before, and no narrow frame that panicked could have
written a cached entry.
