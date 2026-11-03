# canopy/theme-ui

Themed UI components built on CSS custom properties. `Theme` sets the
design tokens (`--theme-*` variables) on a provider element, and every
component reads them, so you never pass a Theme record around.

The components are a styling layer over the headless packages:

| Headless package | Owns | Themed by |
|---|---|---|
| `canopy/headless-ui` | Dialog, Tabs, Select, Slider, Splitter, ToggleGroup, Carousel, Table, Toast, Button, Alert, Menu, ... | `Theme.<Name>` |
| `canopy/color-ui` | ColorSlider, ColorArea, ColorWheel, ColorField, ColorPicker, ColorSwatch | `Theme.Color*` |
| `canopy/date-ui` | Calendar, RangeCalendar, DatePicker, DateRangePicker, DateField, TimeField | `Theme.Calendar`, `Theme.Date*`, `Theme.TimeField` |

The headless package owns the state, the keyboard handling and the ARIA
attributes. The Theme module only styles what the headless package gives
it. No Theme module adds a `role` without the behaviour behind it.

## Usage

Stateful components re-export the headless TEA (`State`, `Msg`, `OutMsg`,
`init`, `update`, sometimes `subscriptions` and queries). Their `view`
takes a message wrapper and the state:

```elm
import Theme.Slider

type alias Model = { volume : Theme.Slider.State }

init = { volume = Theme.Slider.init { value = 50 } }

sliderAttrs = [ Theme.Slider.minValue 0, Theme.Slider.maxValue 100, Theme.Slider.accent ]

view model =
    Theme.Slider.view "volume" "Volume" VolumeMsg sliderAttrs model.volume

update (VolumeMsg sub) model =
    let ( volume, _ ) = Theme.Slider.update sliderAttrs sub model.volume in
    { model | volume = volume }
```

When the behaviour settings matter to `update` (range, step, loop, items,
columns), `update` takes the same attributes or data as `view`.

The color and date components take the headless `Config` record. Each has
a `config` helper with defaults:

```elm
cfg = Theme.Calendar.config "due" today          -- Sunday first, English labels
Theme.Calendar.view CalendarMsg { cfg | weekStart = Time.Mon } [ Theme.Calendar.sm ] model.calendar
```

Components that track pointer drags (ColorSlider, ColorArea, ColorWheel,
ColorPicker) and Toast (auto-dismiss) also have `subscriptions`.

Stateless components (`Theme.Button`, `Theme.Alert`, `Theme.ColorSwatch`,
`Theme.Table.static`, layout) are plain `view` functions.

## Attributes

Every component takes a list of attributes. Most have the sizes
`xs`/`sm`/`md`/`lg`/`xl`, the color schemes
`primary`/`secondary`/`accent`/`neutral`/`success`/`warning`/`danger`,
the variants `solid`/`outline`/`ghost`/`subtle` where they apply, and
`htmlAttributes` for raw attributes on the outer element.

See CHANGELOG.md for the 3.0.0 migration.
