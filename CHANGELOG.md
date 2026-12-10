# Changelog

Every version is published as a GitHub release when a merge changes the version in `VERSION` (`.github/workflows/auto-release.yml`). Add a `## <version>` section here in the same change.

## 0.1.0

First versioned release of `linkedin-cover-copartner`, a Claude skill that designs a LinkedIn cover with you rather than for you.

- Structured intake: goal, audience, proof, offer, contact path, taste references, brand assets and real profile screenshots.
- Scored layout options (2 to 3) with a recommendation, iterated one change at a time.
- Banner PNGs at 1584x396 and 3168x792, light and dark, with copy tested against four personas.
- A view simulation sheet (`scripts/simulate_views.py`) that checks each draft in desktop, mobile and side-panel views, plus `scripts/measure_from_screenshot.py` for safe zones.
- Built from a real 23-version design engagement; examples in `examples/`.
