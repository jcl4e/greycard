# The catalog URI's UNC and verbatim paths (2026-12-09)

The Lightroom catalog is opened through SQLite's URI mode with
`immutable=1`, so a catalog on a share is read without a journal or a
lock the share cannot hold. `immutable_uri` slashed the path and
prefixed it: a path starting with `/` got `file://`, anything else
`file:///`. That is right for `/home/...` and `C:/...`, but a UNC path
`//server/share` also starts with `/`, and came out as
`file:////server/share/...` — an empty authority followed by a slash,
which SQLite does not read as the host. A verbatim `//?/C:/...` came
out the same mangled way.

## What changed

The string work moved to `immutable_uri_text`, which picks the prefix
from the path's shape:

- `//server/share/...` keeps the four-slash form
  `file:////server/share/...` that a path starting with `/` always got:
  the bundled SQLite is built without `SQLITE_ALLOW_URI_AUTHORITY`, so
  it refuses any authority but the empty one ("invalid uri authority"),
  and the empty authority plus the slashed path is the form it reads
  as a UNC path.
- `//?/UNC/server/share/...` folds to `//server/share/...` and gets
  the same four-slash form; `//?/C:/...` drops the verbatim prefix and
  gets `file:///C:/...`. The prefix names the same path without the
  Win32 normalization that would mangle it.
- `/home/...` keeps `file:///home/...`, `C:/...` keeps `file:///C:/...`.

The percent-escaping of `%`, `?`, and `#` is unchanged. The tests
cover each shape, and one makes a real database, closes it, and opens
it again through `immutable_uri` with the flags the catalog open
uses, asserting the read works and no `-wal` or `-shm` is made beside
it.
