Lantern supports the automatic generation of citations and bibliographies. Citations are rendered using the [Citation Style Language](https://docs.citationstyles.org/en/stable/specification.html) specification. By default, Lantern uses the [Chicago Manual of Style](https://chicagomanualofstyle.org/) author-date format. Lantern uses the [BibTeX](https://en.wikibooks.org/wiki/LaTeX/Bibliographies_with_biblatex_and_biber) file format for storing reference entries, but you can use other formats if you prefer. 

**Process:**

- Add a citation to a bibliographic data file (`references.bib`)
- Reference the citation using a unique identifier

## Bibliographic Data Files

Lantern provides `references.bib` file for you to add your textbook's bibliographic data. You can add to this file manually or supply your own file. Many reference managers (e.g. Zotero, EndNote, etc.) will allow you to export bibliographies in machine-readable formats. Lantern can use these bibliography formats:

| Format | File extension |
|-|-|
| BibLaTeX | `.bib` |
| BibTeX | `.bibtex` |
| CSL JSON | `.json` |
| CSL YAML | `.yaml` |

The easiest way to format a citation for machine-readability is to search for the item in [Google Scholar](https://scholar.google.com/), click on the `Cite` button, then select the `BibTeX` option. This will render the `BibTeX` citation in your web browser for you to copy and paste directly into the `references.bib` file. 

Here's an example of a `BibTeX` citation:

```t
@article{krewinkel2017formatting,
  title={Formatting Open Science: agilely creating multiple document formats for academic manuscripts with Pandoc Scholar},
  author={Krewinkel, Albert and Winkler, Robert},
  journal={PeerJ computer science},
  volume={3},
  pages={e112},
  year={2017},
  publisher={PeerJ Inc.}
}
```

Most reference management software will let you export your bibliographies as a file in one or more of these formats. We recommend either the `.bib` or `.bibtex` formats for best results. After your export the file, you can either copy and paste the text to the `references.bib` file.

## In-text Citations

Within the markdown chapter files, citations go inside square brackets. Multiple references within citations are separated by semicolons. 

Each citation must have a unique identifier that is composed of `@` + the citation identifier from the bibliographic data file. Unique identifiers for citations typically follow a naming convention: author's last name + publication year + first word of title (no spaces, all lowercase). In the above example, the unique identifier is `krewinkel2017formatting`. 

The citation key must begin with a letter, digit, or `_`, and may contain alphanumerics, `_`, and internal punctuation characters (`:.#$%&-+?<>~/`). Here are some examples:

```

Blah blah [see @doe99, pp. 33-35; also @smith04, chap. 1].

Blah blah [@doe99, pp. 33-35, 38-39 and *passim*].

Blah blah [@smith04; @doe99].

```

For more information about in-text citation formatting, see [Pandoc's citation syntax documentation](https://pandoc.org/MANUAL.html#extension-citations). 