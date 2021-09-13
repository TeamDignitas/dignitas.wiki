Dignitas comes with support for two color schemes: light mode and dark mode. If you are setting up your own instance of Dignitas, you can choose which of these to enable and, if you wish to enable both, which one to make the default. To do so, you can change the value of `COLOR_SCHEMES` in `Config.php`. Before you do that, please read a bit about dark mode, its pros and cons.

With the default settings, Dignitas will obey, in priority order:

1. The dark mode toggle at the top-right of the page.
2. The user's browser setting (`prefers-color-scheme`).
3. The first value defined in `Config.php::COLOR_SCHEMES`.

Please be aware that `prefers-color-scheme` is somewhat [ambiguous](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme). When it is set to `dark`, it means that the user prefers the dark mode. However, when it is set to `light`, it can mean __(a)__ either that the user prefers the light mode or __(b)__ that the user never touched that browser setting (and possibly doesn't even know the setting exists).

You can set `COLOR_SCHEMES` to one of these values:

1. `[ 'light' ]`: Support light mode only, regardless of the user preference. Hide the dark mode toggle.
2. `[ 'light' ]`: Same, but for dark mode.
3. `[ 'dark', 'light']`: Support both modes, use dark mode unless the user overrides it.
4. `[ 'light', 'dark']`: Support both modes, use light mode unless the user overrides it.

We recommend avoiding option 3. It may be tempting to choose option 3 to help mobile users save battery. However, this will cause you to disobey users who knowingly chose to leave their browser in light mode. Because `prefers-color-scheme` defaults to light, Dignitas should do the same.