<details>
<summary><h1>🛠️ Installation</h1></summary>

⚠️ Instructions still in progress. ⚠️

```sh
# (Optional) Back up your old config
mv ~/.config/awesome ~/.config/awesome.backup

# Install dependencies
yay -S awesome-luajit-git luajit picom-ftlabs-git gcalcli
sudo pacman -S task timew curl upower ledger

# Clone
git clone --recurse-submodules https://github.com/garado/cozy.git ~/.config/awesome
cd ~/.config/awesome
cp cozyconf/default.lua cozyconf/init.lua
```

</details>

<details>
<summary><h1>🧰 Setup</h1></summary>
Cozy is integrated with a lot of different external tools. Here's how to set them up.

## Google Calendar (gcalcli)
Follow the instructions to get your own <a href="https://github.com/insanum/gcalcli#howto" target="_blank">gcalcli API token</a>.

The authorization expires every ~2 weeks and you will need to re-login to your Google account when that happens. Cozy/gcalcli will open a browser with the reauth stuff automatically when that time comes. (If it doesn't open, try refreshing the calendar tab again.)

## Taskwarrior
Cozy is built specifically for my Taskwarrior workflow:
* tags are treated as broader categories and projects are treated as subcategories
* a task can be assigned to only one tag and only one project
* only one task can be active (started) at a time.

Install the following hooks by placing them in the `hooks/` directory of your Taskwarrior data directory, and don't forget to `chmod +x` them. (TODO: put in the hooks lol)

</details>

<details>
<summary><h1>🔧 Personalization</h1></summary>
Most configuration options are self-explanatory and located within `cozyconf/init.lua`.

## Theme switch integrations
TODO

## Control center quick actions
Configure this in `cozyconf/actions.lua`.

There are two types of quick actions you can add - stateless and stateful. There are examples of both in the default actions file.

## Creating your own theme
Custom themes go in their own folder in `themes/colorschemes`. Look at the existing themes for implementation examples. After adding your theme, just restart Awesome and it should show up in the theme switcher.
</details>