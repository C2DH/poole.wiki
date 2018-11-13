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

## Render documents in markdown text

Each document is then identified by a `id` and can be referenced in pages and posts. 
Hence we have a **unique way** of rendering references everywhere in the website.

### A quick example
In order to cite the paper `Towards A New Digital Historicism? Doing History in the Age of Abundance`, 

1. check the corresponding id in the documents table [_data/documents.yaml](https://github.com/C2DH/poole/blob/master/_data/documents.yaml), 
you will find: `fickers-towards-digital-historicism-age-abundance`.

To cite in the text, you simply **create a markdown link** like this one `[ref](fickers-towards-digital-historicism-age-abundance)` linking to the slug. A runtime script in the jekyll layout will transform the link according to the properties specified in the `_data/documents.yaml` table: fields like `year`, `reference`, `authors` and `title` are tthen used to generate the appropriated reference.
         
To display the document (e.g. an image) in a text, simply 

- get the `id` from the table, e.g. `delalande-vincent-historien-cyborg`
- add the `id` as markdown link

### Generating different outputs: simple bibliographic reference or iframe?

If you want to add a reference inside the markdown text, is as easy as adding a **markdown link** using specific text:

- `[cit](delalande-vincent-historien-cyborg)` will be rendered as: `(Nicolas Delalande, Julien Vincent, 2011)` in the html page, linked to the external url specified in the table, in this case [(Nicolas Delalande, Julien Vincent, 2011)](https://www.cairn.info/revue-d-histoire-moderne-et-contemporaine-2011-5-page-5.htm)

- `[ref](delalande-vincent-historien-cyborg)` will be rendered as simple inline reference: Nicolas Delalande, Julien Vincent, *Portrait de l''historien-ne en cyborg*, 2011 [(link)](https://www.cairn.info/revue-d-histoire-moderne-et-contemporaine-2011-5-page-5.htm)

- `[card](delalande-vincent-historien-cyborg)` will be rendered as a **block element** containing the **thumbnail** and a few metadata in a form of a ["bootstrap card"](https://getbootstrap.com/docs/4.0/components/card/). This option should be used only if we have a `thumbnail` property for that record.
