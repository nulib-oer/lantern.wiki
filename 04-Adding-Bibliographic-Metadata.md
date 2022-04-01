The primary metadata file is `metadata.yml`. This is a YAML file that is intended to store data in key-value paires according to strict formatting rules. We recommend [this quick video](https://youtu.be/cdLNKUoMc6c) on YAML syntax for beginners. We also provide [a YAML guide](https://github.com/nulib-oer/lantern/wiki/Metadata/#yaml-guide) below.

> Tip: You can add placeholder information in the file by using the comment syntax. Add a hashtag symbol (`#`) at the beginning of a line to write notes or draft metadata that **will** be saved in the file, but **won't** be used by Lantern to build your project.

`metadata.yml` contains a minimal set of metadata fields, but you can add as many as you need. When you're building the output files of your project, Lantern will use the metadata you provide to fill the templates located in the `templates/` directory. For example, the value you set for `title` will be placed in [this HTML tag](https://github.com/nulib-oer/lantern/blob/main/templates/home.html#L81) when building the homepage for your website.

You can define your own metadata by editing `metadata.yml` and the relevant template file from the `templates/` directory. For a more information on the possibilities of metadata and templates, take a look at the [Pandoc Templates](https://pandoc.org/MANUAL.html#templates) documentation. 

Lantern requires `title`, `author`, and `description` at a minimum. 

## Full Example

Here's a template you can use containing all available fields:

```yml
# publication data

title:
subtitle:
date: # YYYY
doi:
isbn-p:
isbn-e:
url: 
lang: # default is en-us
keywords:
  -
subjects:
  -
contributor:
  - 
description: |
  blah blah blah

copyright:
  holder: 
  statement:  
  statement-uri: 
  license: 
  license-uri:
  exceptions:    
    -
  attribution: |
    blah blah blah  

# author data

author:
  - name:
    affiliation: 
    bio: |
      blah blah blah

# publisher data

publisher:
  name:
  location:
  url:
  disclaimer_url:
  disclaimer_text: |
    blah blah blah
```

## Bibliographic Information

- `title`: the title of your work. If the title contains punctuation, wrap the title in quotes (example: `title: "Long Day's Journey Into Night"`) or format it as a literal block (see: `description` below).

- `subtitle`: the subtitle of your work.

- `author`: The author or authors of the work. This field can contain one or more authors. Each author must have a `name`, but the `affiliation` and `bio` fields are optional. Begin each author entry on a new line, indented, and beginning with a hyphen (`-`) before the `name` attribute.

```yaml
author:
  - name: Chris Diaz
    affiliation: Northwestern University
    bio: |
      Chris Diaz is the Digital Publishing Librarian at Northwestern University. 
  - name: Lauren McKeen McDonald
    affiliation: Northwestern University
    bio: |
      Lauren McKeen McDonald is the Open Education Librarian at Northwestern University. 
```

- `description`: One or more paragraphs that introduce the book to potential readers. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented. Spaces between paragraphs will be preserved in the output. Example:

```yaml
description: |
  This textbook begins with an introduction to theory and concept building, moves to an explanation of causal inference (how do we 'know' whether 
  something is causal?), and then provides a quick introduction to data and hypothesis testing. Following that, each chapter is devoted to a particular 
  research method used within political science: surveys, experiments, large N, small n, game theory, social network analysis, and machine learning. 
  Each chapter follows a similar format and layout to help introduce the method, its advantages, disadvantages, and different applications.
```

- `contributor` (optional): Any contributors to the work, such as editors or research assistants. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `date`: The year the book was published: `YYYY`

- `doi` (optional): A Digital Object Identifier for the book formatted as a number, not as a URL. The templates will use this number to generate a URL for the DOI.

- `isbn-p`: the International Standard Book Number (ISBN) of the print version

- `isbn-e`: the International Standard Book Number (ISBN) of the e-book version

- `url`: the website URL for the book

- `keywords`: Any specific keywords to describe the book. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `subjects`: Any subject areas covered by the books contents, such as the academic discplines that may be interested in using the book for a course. Write each entry as a list item: on a new line, indented, beginning with a hyphen (`-`).

- `lang`: The primary language used within the book. This field sets the language code in the HTML and EPUB output formats to assist web browsers and screen readers. Default is `en-us`.

## Copyright and Licensing

```yaml
copyright:
  holder: person or entity; default is the authors
  statement: In Copyright 
  statement-uri: http://rightsstatements.org/vocab/InC/1.0/
  license: Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) 
  license-uri: https://creativecommons.org/licenses/by-nc/4.0/
  attribution: |
    [Insert preferred citation]
  exceptions:    
    -
```
> Note: the subfields for both `copyright` and `publisher` need to be indented. 

- `copyright`: Contains several subfields to describe the book's copyright and licensing status:

    - `holder`: Specifies the Copyright holder of the book
    
    - `statement`: Specifies the copyright status of the book. We recommend using [Rights Statements](http://rightsstatements.org). The default is "In Copyright"
    
    - `statement-uri`: The uniform resource identifier of the `statement`. If using Rights Statements, this is the URL to the statement definition.
    
    - `license`: The copyright licensed applied to the work. We recommend [Creative Commons](https://creativecommons.org) licenses. 
    
    - `license-uri`: The uniform resource identifier of the `license`. If using Creative Commons, this is the URL to the license definition.

    - `attribution`: The preferred form of attribution for others to reference the work. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented.

    - `exceptions`: Similar fields to `keywords` or `subjects`, this represents a list of items within the book that are **not** covered by the license. This appears on the copyright page of the book. An alternative to using this field is to label the exceptions as such as they appear throughout the book. 

```
publisher:
  name:
  location:
  url:
  disclaimer_url:
  disclaimer_text:

```
- `publisher`: Contains several subfields about the publisher of the book.

    - `name`: The name of the publishing organization
    - `location`: The location of the publishing organization
    - `website`: The website of the publishing organization
    - `disclaimer`: The disclaimer used by the publishing organization on its publications. Format this field as a literal block, where the key is followed by a space and a pipe character (`|`), and the value is on a new line, indented.\

## YAML Guide

YAML's syntax is organized in key-value pairs: 

- the **key** defines the metadata field used by the output templates
- the **value** captures the information about your project

The key must **always** be followed by a colon and a space. There are a number of rules that help with writing valid YAML, such as rules for indentations and spaces. Here are a few: 

- YAML keys should use all lowercase letters
- If the name of the key involves more than one word, the words should be separated by hyphens (i.e. with kebab-case, such as `reference-section-title`)
- Two key value-pairs **cannot** be in the same line. 
- If a key holds multiple values, each value must appear in a new line, intended, and preceded by a dash and a space. 

### Single Value Metadata Fields

> Examples of single value metadata fields: `title`, `subtitle`, `doi`.

A single-value field is structured like this:

```
key: value
```

For example, the title for a textbook called "Theories of Relativity" would be expressed like this in a YAML file:

```yaml
title: Theories of Relativity
```

The key begins a new line in the YAML file and is separated by the value with a colon (`:`) and a space. The value can be a string, [with or without quotations](https://www.yaml.info/learn/quote.html) (quotations can be useful for capturing literal strings, especially if the string of text includes a colon, apostrophe, or other special character). YAML technically can store data types other than strings, but Lantern is mostly concerned with strings of text. 

### Multiple Value Metadata Fields

> Examples of multiple Value Fields: `author`, `keywords`, `subjects`.

Some metadata fields have more than one value. The metadata field for `keywords`, for example, can have multiple values:

```yaml
keywords:
    - textbooks
    - oer
    - digital publishing
```

Each value for `keywords` is identified as a list item. The list item needs to be on a new line, indented, and begin a hyphen symbol (`-`) followed by a space. Some of Lantern's multiple value fields include more specificity. For example, an `author` can have a `name` and an `affiliation`. Here's how Lantern expresses multiple authors in YAML:

```yaml
author:
    -   name: Chris Diaz
        affiliation: Northwestern University
    -   name: Lauren McKeen McDonald
        affiliation: Northwestern University
```

Again, each item in the `author` list is distinguished by the hyphen (`-`). 

### Special Characters and Paragraphs

> Examples of single value metadata fields: `description` and `disclaimer`.

Some characters (like colons, apostrophes, asterisks, or quotations) can cause issues with YAML validation. You might want to use these characters for your titles, subtitles, and description values.

Consider the following titles:

- QUEER HAPPINESS AND SUPPORT: Examining Happiness in LGBTQ+ People and its Relationship with Worsened Parental Relationships After Coming Out (2021)

- Entering the "Real World": An Empirical Investigation of College Graduates' Satisfaction with Life (2010)

- J.D Salinger's novel *The Catcher in the Rye* and the presentation of the crisis of adolescence

These examples contain special characters, specifically quotations, colons and plus signs. The easiest way of avoiding issues with special characters is by using YAML's [literal block](https://learnxinyminutes.com/docs/yaml/) syntax. This syntax uses a pipe character and a new indented block of text to capture a the text with special characters:

```yaml
literal-block: |
    This entire "block of text" will be the value of the 'literal-block' key,
    with line breaks being preserved+

    The literal continues until de-dented, and the leading indentation is
    stripped:

        Any lines that are 'more-indented' keep the rest of their indentation -
        these lines will be indented by 4 spaces.
```

Literal blocks are also useful for writing values of metadata fields that involve entire paragraphs, such as the abstracts.

### YAML Validation

Lantern scripts will produce errors if your `metadata.yml` file is not using valid syntax. This is a common error that you shouldn't worry about if you encounter it (you almost certainly will!). Because pretty much everyone struggles with this, the internet offers countless online YAML valdation tools ([like this one](https://jsonformatter.org/yaml-formatter)) that you can use to help figure out where your syntax might be off. 

If you want to know more about YAML's capabilities in contexts beyond Lantern you can watch this [video](https://www.youtube.com/watch?v=2JE66WFpaII&feature=emb_imp_woyt) or visit this [tutorial](https://www.tutorialspoint.com/yaml/index.htm).