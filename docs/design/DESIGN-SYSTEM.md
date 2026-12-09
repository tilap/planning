---
title: Design system
summary: The visual intent, tokens, themes, palettes, motion, shared components, interaction and accessibility rules of the interface.
status: verified
last_verified: 2026-12-09
covers:
  - src/app/globals.css
  - src/components/**
  - src/lib/sound/**
  - .biome/plugins/**
---

# Design system

The design lives in code: the stylesheet `src/app/globals.css`, the shared components in `src/components`, the sound module `src/lib/sound/sound.ts` and a lint plugin. This document states what they do.

## Visual intent

Warm paper and ink for a home planner: a cream page, dark brown-black text, one rust accent. The display font is Fraunces (titles), the body font Source Sans 3; both are loaded with `next/font` in `src/app/layout.tsx` and exposed as `--font-display` and `--font-sans`.

Write mobile first: classes without a prefix target the phone, `md:` widens for larger screens.

## Role tokens

Colors are named by role, never by hue. They are defined in the `@theme` block of `src/app/globals.css` (`--color-*: initial` removes Tailwind's default palette, so only these exist). Values below are the light paper theme.

| Token | Value | Use |
| ----- | ----- | --- |
| `canvas` | `#f4efe6` | The page background. |
| `surface` | `#fffdf8` | Raised areas: cards, panels, sheets. |
| `fg` | `#1c1917` | Text and icons. |
| `fg-muted` | `#57534e` | Secondary text. |
| `scrim` | `rgb(0 0 0 / 0.5)` | The layer that dims the page behind a panel or sheet. Dark in every theme and palette (never overridden), never used for text. |
| `accent` | `#8f3d1b` | The accent color: filled primary buttons, switches that are on, the current day, the focus ring. |
| `accent-fg` | `#fffdf8` | Text on `accent`. |
| `accent-soft` | `#f3e4d6` | Soft accent fill: pressed and selected states. |
| `line` | `#e4d8c8` | Borders and separators. |
| `track` | `#cbbba6` | The track of a switch that is off. |
| `danger` | `#b42318` | Error text and borders, destructive buttons. |
| `danger-fg` | `#fffdf8` | Text on `danger`. |

A calendar color is event data: it is set inline from the event's calendar and is never a token.

## Spacing, type, radius and shadow tokens

| Token | Value | Use |
| ----- | ----- | --- |
| `--spacing-touch` | 44px | Minimum size of a touch target (`size-touch`, `min-h-touch`). |
| `--spacing-time` | 72px | Width of the time column of an event row (`w-time`). |
| `--text-field` | 16px | Text size of input fields (`text-field`). |
| `--font-sans` | body font, then system sans | Body text. |
| `--font-display` | display font, then serif | Titles. |
| `--radius-card` | 1rem | Cards, the top corners of the sheet. |
| `--radius-control` | 0.625rem | Controls and fields. |
| `--radius-tag` | 0.1875rem | Small tags. |
| `--radius-pill` | 999px | Round buttons and pills. |
| `--shadow-raised` | two soft layers of `rgb(28 25 23)` | Raised surfaces; the side panel. |
| `--shadow-sheet` | `0 -8px 32px rgb(0 0 0 / 0.25)` | The sheet, which casts its shadow upward. |

## Themes and palettes

**Themes.** The appearance preference is `light`, `dark` or `system` (default). The root element carries `data-theme` for `light` and `dark`; with `system` it carries none.

- Light: the paper values above.
- Dark: the same role tokens with warm dark values (`canvas` `#1f1a16`, `surface` `#2a241e`, `fg` `#f7f1e8`, `accent` `#f0b090`, and so on) and a darker `--shadow-raised`. It applies on `html[data-theme="dark"]`, and with `system` when the device prefers dark (`prefers-color-scheme`), unless a palette is set.

**Palettes.** The palette preference is `paper` (default: the themes above, following the appearance), `violet`, `rose` or `gold`. A palette other than `paper` sets `data-palette` on the root element. The three palettes are always dark: each sets `color-scheme: dark` and replaces the role tokens whatever the appearance.

- `violet`: a purple gradient (165°, `#1a1048` to `#4b0f6e` to `#2c0f3a`) painted on a fixed layer behind the page, so its `canvas` and `surface` are translucent; `accent` `#e0a8ff`.
- `rose`: dark plum canvas `#231419`, `accent` `#f4a3bd`.
- `gold`: dark brown canvas `#1d1810`, `accent` `#e6c26a`.

`--color-page` is the flat color behind everything, seen when the page is pulled past its ends. It is `canvas` by default and the first gradient color on `violet`. `useColorScheme` (`src/app/(app)/_includes/use-color-scheme.ts`) applies the preferences to the root element and copies `--color-page` into the `theme-color` meta, which tints the phone's status bar; it copies it again when the device appearance changes.

## Motion

The theme is read from the device after the first paint, so `html` eases its background and text color over 400ms, and the violet gradient layer fades in or out over 400ms.

Named animations, from the `@theme` block:

| Animation | Duration and easing | Use |
| --------- | ------------------- | --- |
| `animate-slide-in` / `animate-slide-in-left` | 180ms ease-out | A side panel entering from the right / left. |
| `animate-slide-out` / `animate-slide-out-left` | 180ms ease-in | A side panel leaving; starts from the finger position (`--drag`). |
| `animate-slide-up` | 220ms ease-out | The sheet rising. |
| `animate-fade-in` | 150ms ease-out | The scrim appearing. |
| `animate-fade-out` | 150ms ease-in | The scrim leaving; starts from `--drag-opacity`. |
| `animate-float` | 2.4s ease-in-out, infinite alternate | A gentle vertical float of 1rem (the empty-state illustration). |
| `animate-notice-shake` | 650ms ease-out | An error notice dropping in, then shaking. |

Press feedback transitions colors over 150ms.

**`prefers-reduced-motion`**: the theme transitions are removed, press feedback does not transition, the sheet, the side panel, the floating illustration the error notice and the splash spinner do not animate (`motion-reduce:animate-none`, or `motion-safe:` on the notice and the spinner), and a side panel unmounts at once instead of waiting for its exit animation.

## Shared components

**Press feedback** (`src/components/pressable.ts`): the `pressable` class string shared by tappable controls: pointer cursor, `touch-manipulation`, a 150ms color transition, and a 2px `accent` focus outline with a 2px offset, shown for keyboard focus only.

**Sheet** (`src/components/sheet/sheet.tsx`): rises from the bottom over everything (z-index 40), at most `max-w-2xl` wide, with rounded top corners, `shadow-sheet` and a grab handle. It stops 20px below the top of the screen, or at the notch if lower, and pads its bottom with the safe area. Its header holds the title in the display font and a close button of 44px, on the right or on the left (`closeSide`). Opening pushes a history entry; locks the page scroll; focuses the dialog itself and plays the `open` sound (`close` on leaving). It closes with the cross, Escape (handled first, so the layer under it stays), a tap on the scrim, a swipe down of at least 80px from its header, or the back gesture.

**Side panel** (`src/components/side-panel/side-panel.tsx`): a panel entering from the right or the left (`side`), at most `max-w-md` wide, full height, with the scrim at z-index 20 and the panel at 30, `shadow-raised` and a header like the sheet's. Opening pushes a history entry, locks the page scroll, focuses the dialog and plays the `open` sound. It closes with the cross, Escape, a tap on the scrim, a swipe of at least 80px towards its edge (it follows the finger after 12px and snaps back in 150ms when released too early), or the back gesture. It leaves by running the entry animation backwards on its last content, then unmounts.

Both carry `role="dialog"` and `aria-modal`; their close button is silent (`data-sound="none"`) because the layer already plays its own sound.

## Interaction rules

**Left-handed layout.** The `leftHanded` preference (off by default) mirrors the interface: the buttons of the bottom action bar swap sides, the settings panel enters from the right instead of the left, and the close button of the settings and event details panels moves to the left. The event details panel always enters from the right.

**Interface sounds.** The `sound` preference is off by default. When on, `SoundEffects` (`src/components/sound/sound-effects.tsx`) plays a sound per interaction: `tap` on a button or link, `toggleOn` / `toggleOff` on a switch, `select` when a select changes; the layers play `open` and `close`. An element inside `data-sound="none"` is silent. Every sound is a short oscillator note generated with the Web Audio API (`src/lib/sound/sound.ts`): no audio file is downloaded or cached. Peak gain is 0.12, the same sound is not replayed within 30ms, and the audio context is created on the first sound, from a user gesture. Off, nothing plays and no context is created.

**Keyboard shortcuts.** Single letters, handled by `useKeyboardShortcuts` in the event list screen: `p` opens or closes the settings, `s` opens the search, `r` syncs (when online), `n` scrolls to the next day, `b` to the previous day, `t` to today. They are ignored while typing in a field or composing text, with Ctrl, Cmd or Alt held, while a sheet is open, and before the list is shown (loading, login, sync error). While the settings panel is open only `p` works; while the event details panel is open none does.

## Accessibility rules

- **Touch targets**: at least 44px (`--spacing-touch`).
- **Input fields**: 16px text (`--text-field`), so iOS does not zoom on focus.
- **Safe areas**: the viewport is `viewportFit: "cover"`; `body`, the sheet and the side panel pad with `env(safe-area-inset-*)`.
- **Keyboard focus**: controls show a 2px `accent` outline on keyboard focus only (`pressable`). A dialog takes focus itself, not its close button, so the ring does not show on open.
- **Layers**: Escape and the back gesture close the topmost layer; a sheet over a panel closes first.
- **Motion**: see `prefers-reduced-motion` above.

## Lint rule

The Biome plugin `.biome/plugins/no-raw-design-values.grit` fails `pnpm lint` on a double-quoted string that contains a hexadecimal color (3, 4, 6 or 8 digits) or an arbitrary-value class (`text-[13px]`, `bg-[#abc]`), with "Hard-coded design value. Use a token from globals.css." Only tokens are allowed.

Blind spots: it sees only double-quoted strings, so a hex or an arbitrary class in a template literal slips through; and it does not read the stylesheet, so any value written outside the `@theme` block of `src/app/globals.css` is not checked.
