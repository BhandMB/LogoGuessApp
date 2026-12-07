# Image asset quality and fallback review

Use appropriately sized, optimized assets with documented provenance and a consistent visual presentation. Avoid stretching low-resolution images or exposing source filenames that reveal answers prematurely.

Provide a clear placeholder while an image loads and a recoverable fallback when the source fails. Keep answer interaction usable when an optional asset is unavailable.

Prefer appropriately sized formats, lazy-load assets outside the active round, and avoid downloading the same asset repeatedly. Define cache invalidation for changed content.

Provide meaningful alternative text where it does not reveal the answer. Ensure contrast and layout remain usable when images are absent.

Simulate missing assets, slow network, corrupt files, cache refresh, small screens, and high-density displays.