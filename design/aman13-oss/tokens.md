# Tartarus — Design Tokens

Design proposal for Issue #6 · OpenCode ’26

## Color system

| Semantic token | Paper | Night |
|---|---|---|
| `--color-paper` | `#F8F5EE` | `#171719` |
| `--color-surface` | `#FFFDFA` | `#242427` |
| `--color-ink` | `#191919` | `#F8F5EE` |
| `--color-muted` | `#625B54` | `#B9B3AF` |
| `--color-accent` | `#B51E35` | `#FF8195` |
| `--color-border` | `#D8D2C7` | `#49454A` |
| `--color-rose` | `#E8BCC7` | `#65414C` |
| `--color-onAccent` | `#FFFFFF` | `#191919` |

Figma has separate Paper and Night variable collections because the current plan permits one mode per collection. Night previews are separate editable frames. Some original light screen layers use direct fills. Additional light screen treatments include `#F0EBE2` (secondary surface), `#E5DED6` (disabled fill), `#71665E` (disabled text), `#B8AAA0` (drop-zone border), and `#E6DFD4` (bit-plane preview surface).

## Typography

Font family: Inter. Regular 400, Medium 500, Bold 700.

| Role | Size (px) |
|---|---:|
| Micro labels and badges | 12–13 |
| Supporting information | 14–15 |
| Body and controls | 16 |
| Lead copy | 18–19 |
| Section headings | 20–24 |
| Brand | 22 mobile / 28 desktop |
| Page heading | 30 mobile / 42 desktop |
| Desktop landing hero | 56 |
| Error display | 72 mobile / 100 desktop |

## Spacing and layout

Preferred spacing scale (px): 4, 8, 12, 16, 24, 32, 48, 80. Additional local spacing is used where needed by individual layouts.

Desktop width: 1440 px. Typical horizontal margin: 80 px; landing uses 96 px. Mobile width: 390 px with 24 px margins. Heights vary by content. Mobile layouts stack content vertically.

## Radius and borders

| Role | Radius (px) |
|---|---:|
| Stamp badge | 3 |
| Button / input | 6 |
| Panel / drop zone | 8 |
| Landing cards | 12 |

Standard border: 1 px; primary controls use the crimson accent. Drop zones use dashed borders. Decorative rose accents should not convey essential information.

## Component inventory

- Tool card: Running, Found, Nothing, Error, Timeout.
- Button: Primary, Secondary, Disabled.
- Badge: Running, Found, Nothing, Error, Timeout.
- Input: Default, Focus, Error, Disabled.
- Tab: Active, Inactive.
- Toast: Success, Error, Warning.

Use explicit status text, not color alone. Disabled controls must not perform an action. In production, tabs need keyboard navigation, visible focus, accessible names, and reduced-motion support. Sliding transitions and loader motion are intended implementation behavior, not verified working prototype interactions.

## Design rationale

Off-white paper and ink typography establish a calm investigative workspace. Crimson identifies actions and stamp-style status labels. Sakura and wave ornaments reference the event's visual direction without replacing functional content. The night palette provides a low-light alternative. Example results, filenames and progress values are illustrative, not real forensic findings.

## Figma

https://www.figma.com/design/uD6mHD9ShmmtgvmofNhotx/Complete-Design-System
