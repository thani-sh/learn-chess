# 003 - The content list is named by code

## Context

ADR 002 gives the manifest one owner and one job: every shipped asset with its size and hash, which
the worker precaches at install. Nothing checked the other direction — that every path in that list is
fetched by something. At `b52d418` the list held 57 entries and eight of them were read by no module,
no page attribute and no webmanifest icon: three `.ogg` files, two `.woff2` subsets with their two OFL
texts, and the share card. That is 198,772 raw bytes, 187,480 of them gzipped, precached on a child's
connection before the map can draw, and no check could fail on it.

## Decision

`scripts/verify-site.ts` holds the reverse rule: a path `assets/manifest.json` lists must be named by
something the game loads — a quoted `assets/…` string in `src/**`, an `href=` or `src=` attribute in
`index.html`, or a `"src"` in `manifest.webmanifest`.

A path named only by a meta tag does not count. `content="…/assets/share-card.png"` is a string a
sharing service reads, not a request this page makes, so a file that only such a tag names is reported
as unnamed rather than exempted.

`assets/pieces/**` is exempt by directory, because `src/board/art.js` builds those twelve paths from
one template and a name-by-name check is red on all twelve on its first run.

## Consequences

- A file added to the manifest and drawn by nothing fails the check, and the message names the path.
- A file an outside service needs must stay out of the manifest. `assets/share-card.png` stays in the
  tree, still serving `og:image`, and is no longer precached.
- The exemption is a directory and nothing else: a new sprite directory whose paths are built from a
  template is reported until the rule is extended deliberately.
- `CACHE` still changes with any change to what is precached, so a device that holds the old set drops
  it instead of keeping the retired files until the next unrelated shell change.
