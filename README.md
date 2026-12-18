# thunderbird-theme

A personal Thunderbird theme built on `userChrome.css`. It is dark, with floating panes, three-row message cards and tinted unread mails. The colours come from the Noctalia palette and can follow the wallpaper.

Made for Thunderbird 161 on Linux.

## Layout

- `chrome/userChrome.css` is the entry point and only imports the other files.
- `chrome/colors.css` holds the source colours and nothing else.
- `chrome/parts/palette.css` derives the colours the theme works with from them, with more contrast than plain Material.
- `noctalia/colors.css` is a Noctalia template that keeps the source colours in step with the wallpaper.
- `chrome/parts/` holds the rules, one file per area of the window.
- `chrome/parts/narrow.css` holds the half-tile layout, used below a width of 900px.
- `chrome/parts/hyprland.css` hides the window buttons for a tiling window manager. Remove its import on a desktop that needs them.

## Install

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in the config editor.
2. Close Thunderbird.
3. Link or copy the `chrome` folder into the profile folder.
4. Start Thunderbird. It reads the theme once at startup, so every change needs a restart.

## Colours from the wallpaper

With the Noctalia shell the palette follows the wallpaper. Add this block to the Noctalia config and adjust both paths to where the repository lives.

```toml
[theme.templates.user.thunderbird]
input_path = "~/Projects/thunderbird-theme/noctalia/colors.css"
output_path = "~/Projects/thunderbird-theme/chrome/colors.generated.css"
```

Noctalia then writes `chrome/colors.generated.css` after every wallpaper or scheme change. Git ignores that file, and it takes precedence over `chrome/colors.css`. Thunderbird shows the new colours at its next start.

Without Noctalia, change the values in `chrome/colors.css`.

## Settings the design expects

- View, Density, Relaxed (`mail.uidensity` set to 2)
- View, Font Size, 17 (`mail.uifontsize` set to 17)
- Cards view with three rows (`mail.threadpane.cardsview.rowcount` set to 3, the default)
- Tab strip hidden while only one tab is open (`mail.tabs.autoHide` set to true, the default)
