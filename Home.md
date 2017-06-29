## Template

[The template](http://idratherbewriting.com/documentation-theme-jekyll/mydoc/home.html) is designed for multi-project multi-audience generation from common source. We currently only use one project/audience (`crunch`) but vestiges of multiple builds are left intact.

## Local serve

```
jekyll serve -w
```

### Getting up and running

For efficient development you’ll probably want a local jekyll. Here are the [instructions on GitHub](https://help.github.com/articles/setting-up-your-github-pages-site-locally-with-jekyll/). This [getting started](http://idratherbewriting.com/documentation-theme-jekyll/) guide is mostly helpful, but here are some notes from recent (Feb 2016) experience.

1. Use [rvm](https://rvm.io/rvm/install): 
  `\curl -sSL https://get.rvm.io | bash`
1. I had to uninstall-then-reinstall homebrew: 

  ```
  ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"
  /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  ```
1. Now install current ruby to rvm. This takes a while.
  `rvm install ruby-head`
1. Install jekyll and deps.
  `gem install jekyll redcarpet pygments`

## Knowledge base articles

[Adding knowledge base articles](https://github.com/Crunch-io/webdocs/wiki/Adding-knowledge-base-articles)

