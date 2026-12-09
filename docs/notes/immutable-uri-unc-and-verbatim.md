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

- `//?/UNC/server/share/...` and `//server/share/...` get
  `file://server/share/...`, the host as the URI's authority.
- `//?/C:/...` drops the verbatim prefix and gets `file:///C:/...`;
  the prefix names the same path without the Win32 normalization that
  would mangle it.
- `/home/...` keeps `file:///home/...`, `C:/...` keeps `file:///C:/...`.

The percent-escaping of `%`, `?`, and `#` is unchanged, and the tests
cover each shape, including the escapes.
