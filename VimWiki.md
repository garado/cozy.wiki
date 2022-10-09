I use [VimWiki](https://github.com/vimwiki/vimwiki) as a second brain. All of the notes I take get stored in my wiki.

I usually take notes with VimWiki like this: (PDF viewer is Zathura)
<p align="center>
<img align="center" src="https://user-images.githubusercontent.com/50887322/194656421-f392dce0-0c38-4b0c-aea0-8d3560262d2d.png" height="520"/>
</p>

### Backing up
My notes are backed up to Gitlab and are automatically pushed using an hourly cronjob.

### Auto-generated website
I use [Hugo](https://gohugo.io/) to automatically build a website from my notes so that I can access them anywhere. Whenever I push, Gitlab CI automatically updates the website. I've access controlled the site so that it's only visible to me.

<p align="center>
<img src="https://user-images.githubusercontent.com/50887322/194769273-61d85995-705f-4d61-9f60-7154d57f0e7d.png" height="520"/>
<img src="https://user-images.githubusercontent.com/50887322/194769888-9365190f-9c8d-4389-8f6b-bcda02c2951d.jpg" height="520"/>
</p>