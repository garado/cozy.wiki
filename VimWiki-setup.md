Here you will find instructions for setting up your own VimWiki + Hugo + Gitlab Pages notetaking workflow.

This should also work for Github Pages with very minor differences.

# Set up Hugo
Create the root directory for your wiki. For this example we're doing `$HOME/Documents/Wiki`.
<pre><code>mkdir $HOME/Documents/Wiki</code></pre>

Create a new Hugo site within the folder.
<pre><code>cd $HOME/Documents/Wiki
hugo new site .
</code></pre>

Now go and [pick a nice theme.](https://themes.gohugo.io/themes) The theme page should have instructions on how to install it. I use a custom fork of [alex-shpak's hugo-book theme](https://themes.gohugo.io/themes/hugo-book/). Make sure you update `Wiki/config.toml` with your theme name, e.g. `theme = 'hugo-book`.

Hugo needs a few modifications to work properly with VimWiki.

Enable relative links:
<pre><code>mkdir -p $HOME/Documents/Wiki/layouts/_default/_markdown
cd $HOME/Documents/Wiki/layouts/_default/_markdown
touch render-link.html
echo "href=\"{{ (.Page.GetPage .Destination).RelPermalink | safeURL \}}\">{{ .Text | safeHTML }}" > render-link.html
</code></pre>

When I put the actual HTML code in the line above in this wiki page, it keeps turning into an actual link, so it doesn't copy correctly. I don't know how to escape it while also keeping it in a code block so I just removed the anchor tags. You'll have to put them in `render-link.html` yourself.
![image](https://user-images.githubusercontent.com/50887322/194783589-8f549213-37c6-42cc-a4e9-34b9d9910a40.png)

Enable MathJax support:
<pre><code>mkdir -p $HOME/Documents/Wiki/layouts/partials/docs/inject
cd $HOME/Documents/Wiki/layouts/partials/docs/inject
touch head.html
echo "<script type='text/javascript' src='http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML'></script>" > head.html
</code></pre>

# Set up VimWiki
## Basic config
Follow the official [VimWiki installation instructions](https://github.com/vimwiki/vimwiki).

All of your wiki content will reside in `Wiki/content`. Now we need to make a few changes to your wiki's config to reflect this. By default this should go in `.vimrc`.
<pre><code>" Wiki settings
let wiki = {}
let wiki.path = '$HOME/Documents/Wiki/content'

" Hugo's default index page is Wiki/content/_index.md
let wiki.index = '_index'

let wiki.ext = '.md'
let wiki.syntax = 'markdown'

" Add to your list of VimWikis
let g:vimwiki_list = [wiki]
</code></pre>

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

Once you've created your template file, add an autocommand to `.vimrc` to apply the template to all markdown files within your chosen directory. For my rocks example, the directory where the template should be applied is `$HOME/Documents/Wiki/content/geology/catalog`. 
<pre><code>autocmd BufNewFile $HOME/Documents/Wiki/content/geology/catalog/*.md :read $HOME/Documents/Wiki/templates/template.md
</code></pre>

# Set up Gitlab
## Hosting with Gitlab Pages
You should read through the [Gitlab Pages documentation](https://docs.gitlab.com/ee/user/project/pages/) first.

Create a new blank project, then push your wiki directory.
<pre><code>cd $HOME/Documents/wiki
git init --initial-branch=main
git remote add origin git@gitlab.com:<your_username>/wiki.git
git add .
git commit -m "Initial commit"
git push -u origin main
</code></pre>

## Gitlab CI
This part makes it so that every time you push your content, the site automatically updates.

Create the file `Wiki/.gitlab-ci.yml`, then put this in there and push it. **Make sure you update this with your chosen theme.** 

(I got this from the Internet, but I can't remember where...)
<pre><code>image: registry.gitlab.com/pages/hugo/hugo_extended:latest

# Set this if you intend to use Git submodules
variables:
  GIT_SUBMODULE_STRATEGY: recursive
  HUGO_ENV: production

# Update before_script with your theme's Github link
default:
  before_script:
    - apk add --update --no-cache git go
    - git submodule update --init --recursive
    - hugo mod init gitlab.com/pages/hugo
    - hugo mod get -u github.com/THEME_AUTHOR/THEME_NAME

test:
  script:
    - hugo
  rules:
    - if: $CI_COMMIT_REF_NAME != $CI_DEFAULT_BRANCH

pages:
  script:
    - hugo
  artifacts:
    paths:
      - public
  rules:
    - if: $CI_COMMIT_REF_NAME == $CI_DEFAULT_BRANCH
</code></pre>


After you've pushed this, go to `Settings -> Pages` in your Gitlab project page. It should give you a shiny new link to your shiny new website. (Note: if you just see a page about setting up a new `.yml` file, just wait a few minutes - it takes a bit for Gitlab to register that you've added a new `.gitlab-ci.yml`)

Now all you need to do is set the `baseURL` in `Wiki/config.toml` to your new link.

# Extras
Set up an alias to push changes to Gitlab.
<pre><code># 'upw' = upload wiki
alias upw='cd $HOME/Documents/Wiki/content/ ; git add * ; git commit -m "Autobackup wiki content" ; git push'
</code></pre>