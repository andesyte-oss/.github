# Andesyte branding

The approved identity uses the softened, indented Andesyte stone and the
capital-A Quicksand Semibold wordmark. Keep the supplied lockup proportions:
the visible space from the stone to the A is approximately 0.30em.

The supplied SVGs and 512/1024px avatars are copied unchanged from the
[approved kit](https://github.com/lew155s/andesyte-monorepo/tree/72bf72d194e3d6b574eaec1a0618c35466114bf0/apps/www/public/brand/andesyte-t7).
Derived sizes and provenance are documented below. Use supplied artwork as-is;
do not recolour, rotate, stretch, redraw, or change the spacing. Contact press
for another format or an approved partner lockup.

| File | Use |
| --- | --- |
| `avatar-light.svg` | Square icon with a light mark on a dark background. |
| `avatar-dark.svg` | Square icon with a dark mark on a light background. |
| `avatar-500.png` | 500x500 profile icon, proportionally resized from the approved 512px avatar. |
| `avatar-512.png` | 512x512 square profile icon from the approved kit. |
| `avatar-1024.png` | 1024x1024 square profile icon from the approved kit. |
| `andesyte-lockup-light.svg` | Mark and wordmark for light backgrounds. |
| `andesyte-lockup-dark.svg` | Mark and wordmark for dark backgrounds. |
| `social-preview.svg` | Standalone SVG wrapper embedding the approved PNG preview. |
| `social-preview-1280x640.png` | 1280x640 padded derivative of the approved marketing social image. |

The historical `avatar-light.svg` and `avatar-dark.svg` names describe the mark
colour; the kit's `light` and `dark` lockup names describe the background.
Other supplied sizes and formats are available in the approved kit.

## Sized exports

`avatar-500.png` is a proportional Lanczos resize of the supplied 512px avatar.

## Social preview export

`social-preview-1280x640.png` is derived from the approved 1200x630
[marketing social PNG](https://github.com/lew155s/andesyte-monorepo/blob/c088b625607062b3306e5055ea591a8acd33dac9/logos/brand-assets/andesyte-open-graph.png)
(SHA-256 `04fb8a44fcbbfc4b238b81d85c58b23bbbbe3570e387ead4b28b5d5cb7139efb`).
It is proportionally fitted to 1219x640 and centered on a 1280x640 canvas, with
30px left and 31px right padding. The padding extends the source's neutral edge
background colours (`#141416` and `#27272b`) row-by-row. No content is cropped
or redesigned. `social-preview.svg` embeds the generated PNG bytes as a
standalone image, without additional composition. The source PNG is from a
pushed, unmerged, and undeployed branch; the social asset is therefore not yet
part of the monorepo's merged or live release.

## Usage

These assets identify the Andesyte brand and may not be used to imply
endorsement, partnership, or affiliation without permission. For brand or
partnership questions, contact hello@andesyte.com. The files under `logos/`
are third-party marks and are not Andesyte brand assets.
