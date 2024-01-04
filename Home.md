# Welcome to the gma wiki!

### Maybe working locally is better than mucking everything via web interface.  What to do?
* Install git using npm: > npm install git
* Punting (for now?).

### Why is setting a background image to hard?
* Some rather involved description of steps: https://stackoverflow.com/questions/54157109/how-to-render-background-image-in-a-page-generated-by-jekyll
* Details about minama: https://github.com/jekyll/minima

### Useful Links
* Advanced Markdown Tricks: https://gist.github.com/DrSensor/b2a674f42933b2ad6db4c6f7934b32a5
* https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/adding-a-theme-to-your-github-pages-site-using-jekyll
* Supported Themes: https://pages.github.com/themes/
* More About Themes: https://tomcam.github.io/least-github-pages/github-pages-jekyll-themes.html
* https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll
* Available Emojis: https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md
* Tables: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-tables

### I am still struggling with how long it takes for pages to publish and how to track and debug deployments.  
> There is some status under the Actions tab at the repository (gma) level.  
I have seen steps marked 'canceled'.
***
> What are the steps to the process and where is it going wrong?
1) Make changes.
2) Press "Commit changes..."
3) Update commit message and press Commit.
4) Jump over to Actions.
5) Look for "pages build and deployment".  Wait for a green checkmark status.
This time it worked and it did not take four minutes.  Who knows...


### What sort of markdown should I use?  In particular, how do I create links?
* title:
* How to specify a layout (e.g. "page" or "default")?
* How to embed an image file?  Where to store the file? ![alt text](image url)


###  I have two branches, main and my-pages.  Why is the index.md file in my-pages not getting processed into https://illinifanboy.github.io/gma/?
> Never mind.  my-pages is now working.  There must been some sort of publishing delay.  Maybe changing the branch did the deal.  Or, it could be because I started editing using steven.tilashalski and not stilashalski.  steven.tilashalski is the admin (I think).  I will settle for Joy!  Some internet content suggests that it takes approximately four minutes for changes to show.
***
> This, https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site, says "If you are publishing from a branch and your site has not published automatically, make sure someone with admin permissions and a verified email address has pushed to the publishing source."  Is this what the Pull Request thing is all about?

***
> https://github.com/illinifanboy/gma/settings/pages says that main is my pages branch.  Lets change that to my-pages.  Still no joy.
***
> This, https://nicolas-van.github.io/easy-markdown-to-github-pages/, says there is a bunch of stuff that I need to put in _config.yml.  Did I do this already in either main or my-pages?  There is no such file in main and only a minimal one in my-pages.  Let's see if nicholas-van knows what he speaks of.  Still no joy.

***

> Do I need to make my-pages the default branch?  How do I do this?  You use https://github.com/illinifanboy/gma/settings.  This did not fix the problem.  Do I need to change it back?  This example, https://github.com/kbroman/simple_site, only has one branch - no main branch.  No joy.
