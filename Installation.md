I'm in the process of moving install instructions here.

<b>⚠️ This setup is incomplete and under constant development.</b> If you want to use it, be prepared to update frequently. Support is also limited since I'm busy with school.

<h2>🔧 Install</h2>
<b>Install dependencies</b>

For Arch/Arch-based:

<pre><code>yay -S awesome-git gcalcli nerd-fonts-roboto-mono ttf-roboto picom-pijulius-git
pacman -S playerctl rofi scrot pamixer brightnessctl upower task timew ledger mpg123
</code></pre>

<b>Clone repository</b>

<pre><code>git clone --recurse-submodules https://github.com/garado/cozy.git</code></pre>

<b>(Optional) Make a backup of your old configs</b>

<pre><code>cp -r ~/.config/awesome/ ~/.config/awesome.${USER}/
cp -r ~/.config/rofi/ ~/.config/rofi.${USER}/
cp ~/.config/picom.conf ~/.config/picom.${USER}.conf</code></pre>

<b>Copy configs</b>

<pre><code>cd cozy && cp -r awesome/ rofi/ picom.conf ~/.config/</pre></code>

<b>Copy sample_user_variables.lua to user_variables.lua.</b> Edit it how you like.

<pre><code>cp sample_user_variables.lua user_variables.lua</pre></code>

Copy <code>misc/on-add-update-dash</code> and <code>misc/on-modify-update-dash</code> to your Taskwarrior hooks folder (default location is <code>~/.task/hooks</code>). This updates the task widget whenever Taskwarrior tasks are added/modified.

<pre><code>cp misc/on-add-update-dash misc/on-modify-update-dash ~/.task/hooks/</code></pre>

<h2>🔧 Configure</h2>

Most configuration happens in <code>awesome/configuration/*</code> and <code>awesome/user_variables.lua</code>.

Make sure you update <code>configuration/apps.lua</code> with your default terminal/file manager/browser applications.

<b>Themes</b>

Change the theme and style in `user_variables.lua`.


<b>Google Calendar events</b>

- Follow instructions to [set up gcalcli](https://github.com/insanum/gcalcli#login-information)
- The calendar widget checks `~/.cache/awesome/calendar/agenda` for data (in tsv format). It will automatically fetch data if it detects that there is no data in the file.
- To keep your widget updated, periodically update the cache by putting `gcalcli agenda --tsv > ~/.cache/awesome/calendar/agenda` in a cron job.

<b>Pixela habit tracker</b>

- <a href="https://pixe.la/" target="_blank">Read these instructions</a> to create a Pixela account and create your habits
- Install <a href="https://github.com/a-know/pi" target="_blank">pi</a> (command line Pixela tool)
  - The install instructions on pi's Github page don't work, follow this:
  - `go install github.com/a-know/pi/cmd/pi@latest`
  - Put `pi` (located in `$HOME/go/bin`) in your path
  - Set the `PIXELA_USER_NAME` and `PIXELA_USER_TOKEN` environment variables
    - <b>Note:</b>Some login managers like LightDM don't start Awesome in an interactive shell, which means Awesome won't source your .zshrc/.bashrc/.whateverrc and thus won't recognize your Pixela env vars or path if you set them there. As a workaround you can either put your Pixela env vars and `pi` path in a place that's always sourced like `.zshenv`, or you can put your user name and user token directly in `user_variables.lua`.
- Update `user_variables.lua` with the habits you want to display
- The `utils/dash/habits/cache_habits` script caches data from Pixela. Read the script documentation. Run it periodically with a cron job to keep your widget updated. 
