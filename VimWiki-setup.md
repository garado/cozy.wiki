⚠️ **Warning: incomplete documentation**

Here you will find instructions for setting up your own VimWiki + Hugo + Gitlab Pages notetaking workflow.

This should also work for Github Pages with very minor differences.

# Set up Hugo
Create the root directory for your project. For this example we're doing `$HOME/Documents/Wiki`.
<pre><code>mkdir $HOME/Documents/Wiki</code></pre>

Create a new Hugo site within the folder.
<pre><code>cd $HOME/Documents/Wiki
hugo new site .
</code></pre>

(Optional) [Pick a nice theme.](https://themes.gohugo.io/themes) The theme page should have instructions on how to install it. I use a custom fork of [alex-shpak's hugo-book theme](https://themes.gohugo.io/themes/hugo-book/).

# Set up VimWiki
## Basic config

## Getting fancy
### Fancy page headers
Auto insert a fancy header into all new wiki pages using Figlet. Put this in `.vimrc`.
<pre><code>:function Autoheader()
  let fname = expand('%')
 
  " Create header
  let header_text = ""
  let fname_trunc = fnamemodify(fname, ':t:r')
  let header_text = fname_trunc
  let header = "\n" . system("figlet -f pagga " . header_text)

  " Wrap in a code block because if you don't, the header text on the
  " Hugo-generated site will look really weird
  let header = "```" . header . "```\n"

  " Insert header
  execute "normal! i" . header . "\<Esc>"
:endfunction

" Call autoheader function every time a new file with extension .md is created
autocmd BufNewFile *.md :call Autoheader()
</code></pre>

### Templates
I have a rock/mineral collection and each rock gets its own page in my wiki. Each rock page has the same general structure and every time I make a page for a new rock, a page template like the following is automatically applied.

<img src="https://user-images.githubusercontent.com/50887322/194779013-006b9c65-3ccf-498c-8f62-d02b5c850e76.png" height="400"/>


To do something similar, create a directory to hold your template files.
<pre><code>mkdir $HOME/Documents/Wiki/templates
</code></pre>

Once you've created your template file, add an autocommand to `.vimrc` to apply the template to all markdown files within your chosen directory. For this example, the directory where the template should be applied is `$HOME/Documents/Wiki/content/geology/catalog`. 
<pre><code>autocmd BufNewFile $HOME/Documents/Wiki/content/geology/catalog/*.md :read $HOME/Documents/Wiki/templates/template.md
</code></pre>

# Set up Gitlab
## Hosting with Gitlab Pages

## Gitlab CI to autoupdate website

# Extras
Set up an alias to push changes to Gitlab.
<pre><code># 'upw' = upload wiki
alias upw='cd $HOME/Documents/Wiki/content/ ; git add * ; git commit -m "Autobackup wiki content" ; git push'
</code></pre>