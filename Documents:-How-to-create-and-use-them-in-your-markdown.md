Documents are images, videos, links, references listed in the `_data/documents.yaml` file.

This file contains is a yaml table where each entry has at least an `id`, a `type` and a `title`:
```yaml
# list of documents
-
    id: radio-luxembourg-208
    title: Radio Luxembourg - 2018
    type: link
```

According to the type used, a series of additional properties may be needed.
For instance, for the documents which should be represented as "iframe", such as Vimeo or Youtube videos, the `src` field specifies the iframe source:

type        | description
----------- | ----------- 
`vimeo`     | `src` and `thumbnail` fields must be specified, src is the iframe src
`youtube`   | idem


