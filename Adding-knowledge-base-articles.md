Currently the knowledge-base-template-138259707 branch contains the template for adding knowledge base articles. To add an article:

1. Create a markdown file with the content and place it in webdocs/crunch/kb. Any images should be placed in webdocs/crunch/kb/images. Be sure to include header material between the --- at the top of the page (see other markdown files for an example).

2. If you would like the article to be linked in the sidebar, Edit _data/crunch_sidebar.yml. Go to the bottom of the file and add another entry in the form:

```
    - title: Demo
      url: /crunch/kb/kb_demo-article.html
      audience: all
      platform: all
      product: all
      version: all
      output: web, pdf
```

in the position in which you would like it.