# Installation
⚠️ Instructions still in progress. ⚠️

**(Optional) Back up your old config**
```
cp -r ~/.config/awesome ~/.config/awesome.bak
```

**Dependencies**
```
# Basics
yay -S awesome-luajit-git luajit picom-ftlabs-git gcalcli
sudo pacman -S task timew curl upower
```

**Clone**
```
git clone --recurse-submodules https://github.com/garado/cozy.git ~/.config/awesome
```

# Configuration
Most configuration options are self-explanatory and located within `cozyconf/init.lua`.

## Taskwarrior
TODO

## Timewarrior
TODO

## Google Calendar
TODO

## Ledger

## Theme switch integrations
TODO

## Control center quick actions
Configure this in `cozyconf/actions.lua`.

There are two types of quick actions you can add - stateless and stateful. There are examples of both in the default actions file.

## Creating your own theme
Custom themes go in their own folder in `themes/colorschemes`. Look at the existing themes for implementation examples. After adding your theme, just restart Awesome and it should show up in the theme switcher.