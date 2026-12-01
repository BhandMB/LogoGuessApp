# Logo Guess App Image Loading, Cache, and Fallback Strategy

## Purpose

Keep quiz rounds usable when image assets are slow, unavailable, or cached incorrectly.

## Asset metadata

Associate each question with a stable asset identifier, expected dimensions or aspect ratio, content version, and approved source/provenance reference. Avoid deriving asset identity from an untrusted display filename.

## Loading states

Provide explicit loading, loaded, unavailable, and retry states. A broken image must not be mistaken for a deliberately blank clue. Ensure the answer and hint controls remain predictable while an image loads.

## Cache behavior

Use versioned asset URLs or equivalent cache invalidation when content changes. Avoid persisting obsolete or unauthorized assets indefinitely. Define offline behavior and cache size limits.

## Fallback behavior

If an asset fails, provide a controlled retry or skip path according to game rules. Do not reveal the answer through diagnostic text or broken-resource filenames.

## Verification scenarios

- Slow network and image timeout.
- Missing or invalid asset reference.
- Asset updated while an old version is cached.
- Offline launch with cached and uncached questions.
- Retry after connectivity returns.
- Screen-reader announcement for unavailable clue.

## Acceptance criteria

Image states and cache rules are documented, content versioning is deterministic, and failures do not corrupt round progress.
