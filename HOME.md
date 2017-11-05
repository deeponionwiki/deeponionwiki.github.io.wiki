How to use and contribute to this wiki:

The page itself is a github page, with Jekyll
<https://pages.github.com>  

<https://jekyllrb.com>

The integration of the github wiki into the page, is a git submodule, added to the project like this:
    git submodule add https://github.com/deeponionwiki/deeponionwiki.github.io.wiki.git docs
Which creates a folder that actually is the repo for the wiki.

ToDo:
Try to set up a webhook that automatically updates the site repository when the wiki repository changes.
WebSub may be a clue.