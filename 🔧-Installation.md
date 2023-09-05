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
sudo pacman -S task timew curl
```

**Clone**
```
git clone --recurse-submodules https://github.com/garado/cozy.git ~/.config/awesome
```

# Configuration
Most configuration options are self-explanatory and located within `cozyconf/init.lua`.

## Control center quick actions
Configure this in `cozyconf/actions.lua`.