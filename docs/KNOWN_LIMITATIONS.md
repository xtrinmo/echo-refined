# Known limitations

These are upstream limitations that were previously marked with bare `TODO` comments in the
code. They are documented here instead so the codebase stays clean and honest about behavior.

## Album explicit badges

- `AlbumItem.explicit` is currently always `false` for albums loaded from YouTube Music
  album pages (`innertube/.../YouTube.kt`). The header renderer models
  (`MusicResponsiveHeaderRenderer`, `MusicDetailHeaderRenderer`) do not expose explicit badge
  lists yet, so album-level explicit status is not parsed. Track-level `explicit` flags are
  extracted normally from song list items.
- Fixing this needs a verified response sample with album badges added to the models.

## Backdrop position under outer transformations

- `LayerBackdrop.kt` computes the layer offset with `localPositionOf`; when a backdrop layer
  sits under nested transforms or a different window hierarchy, that call can throw or give
  an inaccurate position. The code falls back to window-position subtraction. Nested
  transforms may therefore render the backdrop slightly offset until the coordinate transform
  is reworked.

## Mirror-specific

- This repository is not the official release channel; there is no Play Store listing, OTA
  update, or support commitment. Open an issue upstream for official support.
- Some upstream maintenance workflows (labeler, stale bot) may target upstream repositories or
  require repository secrets not configured in this mirror.
