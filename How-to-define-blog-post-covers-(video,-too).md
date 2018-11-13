The list of documents in `_data/documents.yaml` can be actually used as covers in _layouts.

Define a document cover in the yaml front matter of the page or the blog post:
```yaml
---
layout: post
title: "Methodische Annäherungen an Ton- und Bild-Quellen bei Popkult60"
category: event
cover:
  document: name-of-your-choice
  caption: caption for this document in this page
tags:
  - radio
---
```



The `src` property of the document will be used.
```yaml
# _data/documents.yaml
-
  id: name-of-your-choice
  src: https://unique.url
  thumbnail: https://unique.url.thumbnail.image
  type: iframe
