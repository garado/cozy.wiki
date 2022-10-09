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

# Set up VimWiki
## Basic config
### Fancy page headers
Auto insert a fancy header into all new wiki pages using Figlet. Put this in `.vimrc`.
<pre><code>:function Autoheader()
  let vault_home = "$HOME/Documents/Wiki/content"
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
I have a rock/mineral collection and each rock gets its own page in my wiki. I want each rock page to follow a very specific template:
<img src=https://user-images.githubusercontent.com/50887322/194779013-006b9c65-3ccf-498c-8f62-d02b5c850e76.png height="520"\>

# Extras
Set up an alias to push changes to Gitlab.
<pre><code># 'upw' = upload wiki
alias upw='cd $HOME/Documents/Wiki/content/ ; git add * ; git commit -m "Autobackup wiki content" ; git push'
</code></pre>