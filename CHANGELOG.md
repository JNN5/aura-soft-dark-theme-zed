# Changelog

All notable changes to the Aura Soft Dark Zed theme will be documented in this file.

Format guidelines:
- Use Semantic Versioning (MAJOR.MINOR.PATCH).
- Group entries under: Added, Changed, Fixed, Removed, Deprecated, Security (omit sections that are empty).
- Newest version goes on top.
- Keep descriptions concise but meaningful.
- When introducing a new variant or significant palette shift, explain rationale briefly.

## [Unreleased]

### Planned
- Light variant (Aura Soft Light)
- High contrast dark variant
- Optional dimmed comments toggle
- Accent rotation experimentation
- Accessibility (contrast) audit notes
- Additional screenshots & language samples

---

## [0.1.0] - 2025-09-19

### Added
- Initial publication scaffold:
  - `themes/aura-soft-dark.json` (core dark theme)
  - `extension.toml` manifest
  - `README.md` with philosophy, roadmap, palette table
  - MIT `LICENSE`
  - Inline changelog bootstrap

### Notes
- Theme intentionally ships with full explicit style map (including nulls) to make future tweaking transparent.
- Palette centers on a violet / aqua / amber triad to balance structure, data, and emphasis.
- Active line uses a translucent accent (`#a394f033`) to avoid harsh highlight bands.

---

## Versioning Policy

- PATCH: Small hue/contrast adjustments that retain overall identity; metadata fixes.
- MINOR: New variants (e.g. light, high contrast) or additional semantic token distinctions.
- MAJOR: Broad palette rework or breaking perceptual changes affecting user expectations.

---

## Maintenance Tips (for future updates)

- When adjusting a color, verify contrast (WCAG) for editor foreground vs background (aim ≥ 4.5:1 where feasible).
- Avoid gratuitous churn; consistency is part of the brand.
- Document rationale for any removal or reassignment of semantic token colors.

---

(Replace YYYY-MM-DD with the release date when tagging 0.1.0.)