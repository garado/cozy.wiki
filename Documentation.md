# File structure

```

```

> /

Root folder containing `rc.lua`.

> /cozyconf

User's custom configuration.

> /frontend

Code for defining all UIs.

> /backend/cozy

Code for managing the state of all of Cozy's popups.

> /backend/system

Functions for interfacing with other programs on your system like gcalcli, Taskwarrior, etc.

> /modules

Git submodules and in general code written by other people to be imported into this project.

> /sysconf

Window management settings.

> /theme

Everything related to theming, including palette generation and colorscheme definitions.

> /utils

Helper functions/scripts.

> /wibox

Overriding default wibox behavior (mainly for hot reloading the theme).

> /extras

Stuff that didn't quite fit anywhere else, like Picom configurations, Taskwarrior hooks, and the default cozyconf.