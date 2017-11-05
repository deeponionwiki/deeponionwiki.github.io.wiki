How to use and contribute to this wiki:

The page itself is a github page, with Jekyll
https://pages.github.com https://jekyllrb.com

The integration of the github wiki into the page, is a git submodule, added to the project like this:
    git submodule add https://github.com/deeponionwiki/deeponionwiki.github.io.wiki.git docs
Which creates a folder that actually is the repo for the wiki.
As it is now, the page (Jekyll) sees this (README.md) as the main page (there seems to be some limitations set by github, or the developer couldn't figure out how to do this), while the github wiki defaults to HOME.md.