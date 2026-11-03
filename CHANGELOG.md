# Changelog

## 3.0.0

Every interactive Theme component now renders through its headless
package (`canopy/headless-ui`, `canopy/color-ui`, `canopy/date-ui`) instead
of drawing its own markup. Before, 23 components drew their own markup,
and most of them used ARIA roles (`slider`, `grid`, `dialog`, `tablist`,
`separator`, `spinbutton`, ...) with no keyboard handling or state behind
them. Now each stateful one re-exports the headless
`State`, `Msg`, `OutMsg`, `init` and `update` and only adds the theme
styling. This is a breaking release: each stateful component now takes a
message wrapper and a `State`.

New dependencies: `canopy/datetime` and `canopy/time`. The minimum
`canopy/headless-ui` is now 2.0.0.

### The common shape

```elm
-- model
picker : Theme.ColorPicker.State

-- init
Theme.ColorPicker.init { color = brand }

-- view
Theme.ColorPicker.view PickerMsg cfg [ Theme.ColorPicker.accent ] model.picker

-- update
PickerMsg sub ->
    let ( picker, out ) = Theme.ColorPicker.update cfg sub model.picker in ...
```

Some components need the behaviour settings in both `update` and `view`
(range, step, loop, items, columns). For those, `update` takes the same
argument as `view`, so the two cannot disagree. The color and date
components take the headless `Config` record and have a `config` helper
with sensible defaults (`{ cfg | weekStart = Time.Mon }` to change one).

### Changed (migration)

| Module | Before | Now |
|---|---|---|
| `Theme.Dialog` | `view open content attrs` | `view id toMsg content attrs state` via `Ui.Dialog` (focus trap, Escape, overlay click, labelled by title/description). New `triggerLabel`, `description`. Re-exports `init`, `update`, `updateWithCmds`, `open`, `close`, `isOpen`. The old close button had no handler; it now closes. |
| `Theme.Slider` | `view value attrs`, `label` attribute | `view id label toMsg attrs state` via `Ui.Slider`; `update attrs`. New `hideLabel`, `largeStep`, `valueText`. |
| `Theme.Tabs` | `tab label isActive content`, `view tabs attrs` | `tab key label content`, `tabDisabled`, `view id toMsg tabs attrs state` via `Ui.Tabs`. New `vertical`, `manual`. |
| `Theme.Select` | `option value label isSelected`, `view isOpen options attrs` | `option value label`, `optionDisabled`, a `Choices` record (`options`, `selected`, `toLabel`), `view id toMsg choices attrs state` via `Ui.Select`; `update choices`. |
| `Theme.Splitter` | `view first second attrs`, `initialPosition`, `minSize` | `view id toMsg first second attrs state` via `Ui.Splitter`; `init attrs`, `update attrs`. `defaultPosition`, `minPosition`, `maxPosition`, `step`, `largeStep`. |
| `Theme.ToggleGroup` | `item label isActive`, `view items attrs` | `item id label`, `itemDisabled`, `init items pressedIds`, `update items attrs`, `view id toMsg items attrs state` via `Ui.ToggleGroup`. New `vertical`, `disabled`, `label`. |
| `Theme.Carousel` | `view activeIndex slides attrs` | `init count attrs`, `update count attrs`, `view id toMsg slides attrs state` via `Ui.Carousel`. New `loop`, `label`. `autoPlay` only marks the carousel as auto-playing (live region off); the app sends `Ui.Carousel.NextSlide` from a timer. |
| `Theme.Table` | `view columns rows attrs` | `static columns rows attrs` is the plain semantic table (no `role`). `view id toMsg columns rows attrs state` is the interactive `Ui.Table` grid with sorting; `sortableColumn key header cell`; `init`, `update columns rows`, `sortColumn`, `sortDirection`. |
| `Theme.Toast` | `view message attrs`, `viewContainer`, color-scheme attributes, `closable` | One toast system: `Ui.Toast` (which absorbed `canopy/toast`). `view toMsg attrs state` renders the whole region; toasts are added with `add`/`addSimple severity message`. Severity picks the color (Info primary, Success, Warning, Error danger). `icon : (Severity -> Html msg) -> Attribute msg`. The position attributes override `Config.position`. |
| `Theme.Button` | renders its own `<button>` | Renders via `Ui.Button`. New `pressed`, `expanded`, `ariaLabel`, `ariaControls`. No longer emits `aria-busy="false"`. |
| `Theme.Alert` | renders its own markup | Renders via `Ui.Alert` (`role="alert"`). The close button renders only when `onClose` is given. |
| `Theme.ColorSwatch` | `view hexString attrs` | `view color attrs` (a `Color.Rgba` record) via `ColorUi.ColorSwatch`; new `label` (default "Color swatch: #rrggbb"). |
| `Theme.ColorSlider` | `view channel value attrs`, own `Channel` type and gradient math | `config id channel color`, `view toMsg cfg attrs state`, `subscriptions cfg toMsg state` via `ColorUi.ColorSlider`. `Channel` is color-ui's. `disabled` moved to `Config`. |
| `Theme.ColorArea` | `view hue x y attrs`, sizes | `config id xChannel yChannel color` (200x200), `view toMsg cfg attrs state`, `subscriptions`. Size comes from `Config.areaWidth/areaHeight`. |
| `Theme.ColorWheel` | `view hue attrs`, sizes | `config id color` (200px), `view toMsg cfg attrs state`, `subscriptions`. `innerRadius` kept. |
| `Theme.ColorField` | `view value attrs`, `label` attribute | `config id label color` (hex), `view toMsg cfg attrs state`. The label comes from `Config`. |
| `Theme.ColorPicker` | `view hex hue attrs`, `showAlpha`, `showHexInput`, sizes, `disabled` | `config id` (`showAlpha = False`, `showField = True`), `view toMsg cfg attrs state`, `subscriptions`, `color`. `showAlpha`/`showField` are `Config` fields. |
| `Theme.Calendar` | `view year month selectedDay days attrs`, `firstDayOfWeek` | `config id today`, `init { focused }`, `update cfg`, `view toMsg cfg attrs state` via `DateUi.Calendar` (grid keyboard model). The first day of the week is `Config.weekStart : Time.Weekday`. |
| `Theme.RangeCalendar` | `view year month start end days attrs` | Same shape as `Theme.Calendar`, via `DateUi.RangeCalendar`; `startDate`, `endDate`. |
| `Theme.DatePicker` | `view isOpen value attrs` | `config id label today`, `init { today }`, `view toMsg cfg attrs state` via `DateUi.DatePicker` (combobox field and calendar dialog); `selectedDate`, `isOpen`. |
| `Theme.DateRangePicker` | `view start end attrs` | `config id label today`, via `DateUi.DateRangePicker`; `selectedRange`, `isOpen`. |
| `Theme.DateField` | `view value attrs` (a text input) | `config id label`, `init { date }`, via `DateUi.DateField` (year/month/day spinbutton segments); `currentDate`, `setDate`. |
| `Theme.TimeField` | `view value attrs`, `use24Hour` | `config id label`, `init { hour, minute, second, use24Hour, showSeconds }`, via `DateUi.TimeField`; `currentTime`. `use24Hour`/`showSeconds` are `Config` fields. |

The date fields no longer take `placeholder`, `disabled` or `required`.
The old ones only changed the styling, and date-ui has no disabled
behaviour yet. The date and color `label` attributes moved into `Config`.

### Added

- `Theme.Styles.radiusVarForSize`, the radius variable name for a size.
  `Theme.Tabs` had its own copy, which now uses this one.

### Fixed

- `Theme.Menu`, `Theme.ContextMenu`, `Theme.Pagination`, `Theme.Popover` and
  `Theme.Menubar` passed `Css.Style` helpers (`fontForSize`,
  `radiusForSize`, `paddingForSize`) where a string was expected, and did
  not compile.
- `Theme.Splitter` wrapped its scheme color twice (`var(--var(--...))`).
