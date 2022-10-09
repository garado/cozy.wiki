I use [VimWiki](https://github.com/vimwiki/vimwiki) as a second brain. All of the notes I take get stored in my wiki.

<img src="https://user-images.githubusercontent.com/50887322/194656421-f392dce0-0c38-4b0c-aea0-8d3560262d2d.png" height="520"/>

### Auto-generated website
I use [Hugo](https://gohugo.io/) to automatically build a website from my notes so that I can access them from any device and I host the site using Gitlab Pages. Whenever I push, Gitlab CI automatically updates the website. I've access controlled the site so that only I can access it.

<img src=https://user-images.githubusercontent.com/50887322/194777078-429272d3-9823-4874-8e3a-6d61789c2db5.png height="520"/>
<img src=https://user-images.githubusercontent.com/50887322/194777221-1f2823fb-b9ae-4588-99f8-9fa8e1347900.jpg height="520"/>

### Live rendering
When I'm writing math notes using MathJax syntax I want to see my changes reflected in real time. I can start a local Hugo server for my notes website and it will watch for changes and render them automatically. Then I can just open the server in a browser and have it side by side with Vim.

![live rendering with hugo](https://user-images.githubusercontent.com/50887322/194783883-d82dc6ad-a992-484a-a371-38899a21eb65.gif)

### Backing up
My notes are backed up to Gitlab and are automatically pushed using an hourly cronjob.

### Convert to Latex
Using `pandoc` I can convert any of my notes to Latex. I use [this fancy template](https://github.com/Wandmalfarbe/pandoc-latex-template).