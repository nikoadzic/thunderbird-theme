# thunderbird-theme

A personal Thunderbird theme built on `userChrome.css`. It is dark, with floating panes, three-row message cards and tinted unread mails. The colours come from the Noctalia palette.

Made for Thunderbird 161 on Linux.

## Layout

- `chrome/userChrome.css` is the entry point and only imports the other files.
- `chrome/colors.css` holds the palette and nothing else.
- `chrome/parts/` holds the rules, one file per area of the window.
- `chrome/parts/narrow.css` holds the half-tile layout, used below a width of 900px.
- `chrome/parts/hyprland.css` hides the window buttons for a tiling window manager. Remove its import on a desktop that needs them.

## Install

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in the config editor.
2. Close Thunderbird.
3. Link or copy the `chrome` folder into the profile folder.
4. Start Thunderbird. It reads the theme once at startup, so every change needs a restart.

## Settings the design expects

- View, Density, Relaxed (`mail.uidensity` set to 2)
- View, Font Size, 15 (`mail.uifontsize` set to 15)
- Cards view with three rows (`mail.threadpane.cardsview.rowcount` set to 3, the default)
- Tab strip hidden while only one tab is open (`mail.tabs.autoHide` set to true, the default)
