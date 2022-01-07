The primary metadata file is `metadata.yml`. This is a YAML file that is intended to store data in key-value paires according to strict formatting rules. We recommend [this quick video](https://youtu.be/cdLNKUoMc6c) on YAML syntax for beginners. 

> Tip: You can add placeholder information in the file by using the comment syntax. Add a hashtag symbol (`#`) at the beginning of a line to write notes or draft metadata that **will** be saved in the file, but **won't** be used by Lantern to build your project.

`metadata.yml` contains a minimal set of metadata fields, but you can add as many as you need. When you're building the output files of your project, Lantern will use the metadata you provide to fill the templates located in the `templates/` directory. For example, the value you set for `title` will be placed in [this HTML tag](https://github.com/nulib-oer/lantern/blob/main/templates/home.html#L81) when building the homepage for your website.

You can define your own metadata by editing `metadata.yml` and the relevant template file from the `templates/` directory. For a more information on the possibilities of metadata and templates, take a look at the [Pandoc Templates](https://pandoc.org/MANUAL.html#templates) documentation. 

## Bibliographic Information

- `title`: the title of your work. If the title contains punctuation, wrap the title in quotes (example: `title: "Long Day's Journey Into Night"`) or format it as a literal block (see: `description` below).

- `subtitle`: the subtitle of your work.

- `author`: The author or authors of the work. This field can contain one or more authors. Each author must have a `name`, but the `affiliation` is optional. Begin each author entry on a new line, indented, and beginning with a hyphen (`-`) before the `name` attribute.

- `contributor` (optional): Any contributors to the work, such as editors or research assistants. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `publication-year`: The year the book was published: `YYYY`

- `doi` (optional): A Digital Object Identifier for the book formatted as a number, not as a URL. The templates will use this number to generate a URL for the DOI.

- `isbn-p`: the International Standard Book Number (ISBN) of the print version

- `isbn-e`: the International Standard Book Number (ISBN) of the e-book version

- `website`: the website URL for the book

- `keywords`: Any specific keywords to describe the book. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `subjects`: Any subject areas covered by the books contents, such as the academic discplines that may be interested in using the book for a course. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `description`: One or more paragraphs that introduce the book to potential readers. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented. Spaces between paragraphs will be preserved in the output.

- `lang`: The primary language used within the book. This field sets the language code in the HTML and EPUB output formats to assist web browsers and screen readers. Default is `en-us`.

## Copyright and Licensing

> Note: the subfields for both `copyright` and `publisher` need to be indented. 

- `copyright`: Contains several subfields to describe the book's copyright and licensing status:

    - `holder`: Specifies the Copyright holder of the book
    
    - `statement`: Specifies the copyright status of the book. We recommend using [Rights Statements](http://rightsstatements.org). The default is "In Copyright"
    
    - `statement-uri`: The uniform resource identifier of the `statement`. If using Rights Statements, this is the URL to the statement definition.
    
    - `license`: The copyright licensed applied to the work. We recommend [Creative Commons](https://creativecommons.org) licenses. 
    
    - `license-uri`: The uniform resource identifier of the `license`. If using Creative Commons, this is the URL to the license definition.

    - `attribution`: The preferred form of attribution for others to reference the work. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented.

    - `exceptions`: Similar fields to `keywords` or `subjects`, this represents a list of items within the book that are **not** covered by the license. This appears on the copyright page of the book. An alternative to using this field is to label the exceptions as such as they appear throughout the book. 

- `publisher`: Contains several subfields about the publisher of the book.

    - `name`: The name of the publishing organization
    - `location`: The location of the publishing organization
    - `website`: The website of the publishing organization
    - `disclaimer`: The disclaimer used by the publishing organization on its publications. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented.