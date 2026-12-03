# Changelog

## [0.2.2]

### Added

- Automated release builds via GitHub Actions: DMG (macOS), ZIP (Windows) and TAR.GZ (Linux) published on GitHub Releases.

## [0.2.1]

### Fixed

- `loop=True`: skip last frame extraction and `Movie` image / `loop=False` handling.
- Black flash on video start: restore `start_image` with `_first_frame`.
- Sort Chronologically: reset `QTableWidget` sort indicator.
- Default video folder: use `videos/` instead of `movies/` when the game has no video folder.

### Added

- Scanner: parse `add` statements in screens for image resolution.
- Patch editor: double-click on Image cell to re-export from game.

## [0.2.0]

### Fixed

- Export mod: generate patch in the real game directory, not in a temp folder.
- Export mod: use `fanvideomod/` subfolders for video/image lookup.
- Invalid Ren'Py image names in last frame definitions.
- Duplicate `btn_export` name; added Remove Patch button.
- `start.sh`: auto-recreate corrupted `.venv`.

## [0.1.0]

- Initial release: fan video patch tool for Ren'Py games (extract scenes, build video patches).
