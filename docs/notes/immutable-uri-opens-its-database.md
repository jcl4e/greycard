# An immutable catalog URI, opened in a test (2026-12-09)

The Lightroom catalog is opened through SQLite's URI mode with
`immutable=1`, so a catalog on a share is read without a journal or a
lock the share cannot hold. `immutable_uri` builds that URI from the
path: `file:///C:/...` on Windows, `file:///home/...` elsewhere,
`file:////server/share/...` for a UNC path (the bundled SQLite is built
without `SQLITE_ALLOW_URI_AUTHORITY`, so the empty authority is the
only one it takes), and a verbatim `//?/...` name passed straight
through, which SQLite reads as the verbatim path it is.

## What changed

No behavior change: the `//?/` strip an earlier revision of this
branch made is dropped — master already opens those names, and
stripping the prefix breaks `\\?\Volume{GUID}\...` (which would become
a path on the current drive) and paths long enough to need the prefix.

What stays is the test that actually opens a database through the URI:
`an_immutable_uri_opens_its_database` makes a real database in a
scratch folder, closes it, and opens it again through `immutable_uri`
with the same flags the catalog open uses, asserting the read works
and no `-wal` or `-shm` is made beside it.
