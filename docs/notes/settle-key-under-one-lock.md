# `settle_key` under one lock (2026-12-09)

A frame's key is settled from more than one thread: the window's save
calls `settle_key`, and a thumbnail's or a loupe's `shows` reads the
sidecar and settles it too. `settle_key` used to take the `wants` lock
four times: read the key last shown, ask whether another frame of the
same file may show it, read the row's guess, insert the new `Held`.

Between those, another thread could settle a version of the same file.
The stale-key decision was then made against a `wants` that no longer
matched the one the insert landed in: the version's pictures under the
old key were taken out of the cache while the version showed them, and
the version's own `Held` — written between our read of the row and our
insert — was overwritten, its key forgotten.

## What changed

`settle_key` now holds one `wants` lock for the whole check-and-set:
the old key, the `wanted_elsewhere` answer, the row, and the insert all
see the same map. The pictures of a stale key are taken out after the
lock is dropped, since the cache has its own. `shown_key` and
`wanted_elsewhere` keep their `&self` forms for `reset`, and gain
`shown_key_in` / `wanted_elsewhere_in` that work on an already locked
map, so the two read the same code.

The tests settle two versions of one file from two threads and check
each frame ends at its own key with its row kept, and that a settle
records the turn and keeps the row's guess.
