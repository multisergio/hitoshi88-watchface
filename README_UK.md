# Hitoshi 88 — Android starter (phone-only workflow)

## Status — not installable yet
This archive is an **early Android project scaffold**, not a finished watch face and not a guaranteed buildable APK. It contains Gradle project files, the existing SVG design assets and palette JSON, plus a GitHub Actions workflow that validates the palette data.

The Android manifest intentionally does not register a watch-face service yet. Do not expect an APK to install as a watch face until the renderer, user-editing configuration, and watch-face service are implemented and tested against the chosen Wear OS API.

## Palette requirements
- `config/palettes.json`: 20 dark saturated colors for the left lobe, 20 for the right, 6 logo colors.
- Intended UI: independent left/right color selectors (400 pairings) and separate logo color selector.
- The arrays alone do not implement these controls.

## GitHub
Upload the **contents** of this archive into the root of a private repository. Keep the `.github/workflows/validate.yml` path intact. Run it from the Actions tab to validate the palette file. It does not build an APK.

## Next engineering stage
Implement and validate a Watch Face Format or AndroidX Watch Face service, renderer, preview, and editor options; then add an actual Gradle build workflow and test the generated artifact on a Galaxy Watch 8. Do not add signing secrets or tokens to the repository.
