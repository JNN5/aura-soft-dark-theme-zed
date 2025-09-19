# Aura Soft Dark (Zed Theme)

A soft, contrast-balanced dark theme for the Zed editor built around a calm triad:
- Violet: creativity & structure (`#a277ff`)
- Aqua: clarity & motion (`#61ffca`)
- Amber: focus & highlights (`#ffca85`)

The goal: reduce eye fatigue while keeping strong token differentiation and gentle UI contrast.

---

## Features

- Moderated background (`#21202e`) with subtle depth panels
- Clear semantic colors for functions, keywords, strings, and types
- Unified palette across code editor + terminal
- Minimal glare: no pure white; foreground tuned for sustained reading
- Intentional reuse of accent hues for conceptual grouping
- Easily extensible (add light or high-contrast variants later)

---

## Installation (Development Mode)

Until the extension is published:

1. Clone (or copy) this folder somewhere outside your Zed config, for example:
   `git clone https://github.com/JNN5/aura-soft-dark-theme-zed.git`
2. In Zed: Command Palette → “Extensions: Install Dev Extension”
3. Select the folder containing `extension.toml`.
4. Open Settings and set:
   `"theme": "Aura Soft Dark"`

To force a reload after edits:
- Command Palette → “Developer: Reload Themes”
  (or restart Zed)

---

## (Planned) Marketplace Installation

Once accepted into the official Zed extension index:

1. Open the Extensions panel in Zed.
2. Search for “Aura Soft Dark”.
3. Click Install.
4. Activate via Settings or Command Palette → “Theme: Select Theme”.

---

## Palette Overview

| Role / Intent        | Color     | Notes                          |
|----------------------|-----------|--------------------------------|
| Background           | #21202e   | Base editor + terminal         |
| Surface Element      | #121016   | Title bar / lowered surfaces   |
| Active Line Accent   | #a394f033 | Subtle translucency            |
| Primary Accent       | #a277ff   | Keywords / tags / constructs   |
| Secondary Accent     | #61ffca   | Strings / numbers / values     |
| Highlight / Warm     | #ffca85   | Functions / emphasis           |
| Type / Cool Contrast | #82e2ff   | Types & type-like identifiers  |
| Comment              | #6d6d6d   | Muted, mid-contrast            |
| Error                | #ff6767   | Fail / critical states         |
| Warning              | #ffca85   | Non-blocking issues            |
| Added / Created      | #61ffca   | VCS additions                  |
| Deleted              | #ff6767   | VCS deletions                  |
| Conflict             | #a277ff   | Merge conflict marker          |

Terminal ANSI colors intentionally map into the theme’s triad to avoid visual fragmentation.

---

## Philosophy

1. Cohesion over maximal differentiation—reuse related hues to reduce mental load.
2. Muted UI chrome; emphasize syntax and content.
3. Avoid stark black/white extremes; keep luminance comfortable.
4. Provide predictable emotional palette: calm neutrals, purposeful accents.

---

## Roadmap

- [ ] Light variant (`Aura Soft Light`)
- [ ] High contrast dark variant
- [ ] Optional dimmed comments toggle
- [ ] Accent rotation experimentation
- [ ] Accessibility audit (WCAG contrast notes)
- [ ] Screenshots for multiple languages

Feel free to open issues suggesting priorities.

---

## Contributing

Pull requests welcome! Suggested contribution types:

- Palette refinement (with rationale / contrast metrics)
- Additional variants (place new JSON under `themes/`)
- Performance / cleanup (removal of redundant `null` keys)
- README improvements (screenshots, comparisons)

Contribution Guidelines:
1. Keep semantic color intent consistent.
2. Provide before/after screenshots for visible changes.
3. Update `version` in `extension.toml` (patch for tweaks, minor for variants).
4. Add a CHANGELOG entry (see below).

---

## Versioning

Semantic Versioning:
- MAJOR: Significant palette overhaul or breaking tone changes
- MINOR: New variants or new semantic token groups
- PATCH: Small hue/contrast adjustments or metadata fixes

Tag releases in git:
`git tag v0.1.0 && git push --tags`

---

## Changelog

See `CHANGELOG.md` for full history.

Current:
- v0.1.0 – Initial release (dark variant)

---

## License

This theme is released under the MIT License. See `LICENSE` file once added.

SPDX-Identifier: MIT

---

## Screenshots

(Placeholder — please add)
- TypeScript sample
- Rust sample
- Markdown preview
- Diff view
- Terminal pane

---

## Publishing Checklist

Before submitting to the Zed extension index:
- [ ] `extension.toml` has accurate `repository` URL
- [ ] MIT `LICENSE` file present
- [ ] Screenshots added
- [ ] Theme name matches `"name"` in JSON
- [ ] Version bumped appropriately
- [ ] README updated (remove placeholders)

---

## FAQ

Q: Why reuse the same hue for keyword and tag?
A: Encourages structural recognition without overwhelming token diversity; strings & values still pop distinctly.

Q: Why translucent active line?
A: Keeps rhythm without heavy highlight bars; blends with neutral background.

Q: Can I customize accents?
A: Yes—add or adjust the `"accents"` array in the theme JSON to experiment with rotating UI accents (future-facing).

---

## Credits

Designed & maintained by: JNN5  
Inspiration sources: soft dark palettes, aurora gradients, semantic triadic harmony.

---

Happy coding. If you ship something cool with this theme, let me know!