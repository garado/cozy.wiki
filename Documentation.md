# File structure

```
├── backend
│   ├── cozy    // manage state of cozy's popups
│   └── system  // interfacing with other apps (taskw, timew, gcalcli, etc.)
├── cozyconf    // user configuration
├── extras      // stuff that didn't fit anywhere else - picom configs, Taskw hooks, etc
├── frontend    // creating and defining UIs
├── modules     // code written by other people that I'm importing
├── sysconf     // window management setttings (restructuring this soon)
├── theme       // everything to do with theming (palette generation, colorschemes, etc)
├── utils       // helper functions and scripts
└── wibox       // override default wibox code (for hot reloading theme)
```