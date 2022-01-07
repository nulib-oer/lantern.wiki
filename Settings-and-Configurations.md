Lantern provides several files that can be used to adjust the settings and configurations for each output format. 

## Output File Settings

The [`lantern.sh`](https://github.com/nulib-oer/lantern/blob/main/lantern.sh) script includes a settings that govern the actual files that are generated from Lantern. These include:

- `output_filename`: Specify the filename for all output formats, except HTML. Default is `'text'`

- `output_directory`: Specify the directory name to which the output files will be written. Default is `'public'`

- `output_formats`: List of formats you want to Lantern to generate. Default is `'html'`. for all formats, change to `'html pdf epub docx markdown oai'`


## Publication Settings

The [`settings/config.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/config.yml) file contains options for various options available in [Pandoc](https://pandoc.org/MANUAL.html#options) and [pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/). 

- `lang`: Identifies the main language of the document using IETF language tags (following the [BCP 47](https://www.rfc-editor.org/info/bcp47) standard), such as en or en-GB. 

- `toc-title`: The label used for the Table of Contents

- `reference-section-title`: The label used for the references/ bibliography section heading

- `link-citations`: Citations will be hyperlinked to the corresponding bibliography entries (for author-date and numerical styles only)

## LaTeX settings

_Lantern generates PDFs using LaTeX by default._

- `paper:` These settings will help you define the paper size for the generated PDF file. If using a print-on-demand service, modify these settings according to their specifications for interior PDF files.

## ConTeXt settings

_Lantern provides a [template](https://github.com/nulib-oer/lantern/blob/main/templates/lantern.context.tex) for using [ConTeXt](https://wiki.contextgarden.net/Main_Page) for generating PDFs, but this template is not enabled by default._

```
papersize: a4 # a4, a5, letter
fontsize: 12pt
mainfont: DejaVu serif
sansfont: DejaVu sans
monofont: DejaVu sansmono
mathfont: Latin Modern Math
# available fonts: https://wiki.contextgarden.net/ConTeXt_distribution%27s_Fonts
linkcolor: Sapphire 
# available colors: https://wiki.contextgarden.net/Color#Crayola_crayon_colors
linkstyle: bold # normal, bold, slanted, boldslanted, type, cap, small
```

## Format-specific Settings

Lantern uses [Pandoc's Default Files](https://pandoc.org/MANUAL.html#default-files) feature to store configurations for each output format:

- [`settings/html.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/html.yml)
- {`settings/latex.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/latex.yml)
- [`settings/epub.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/epub.yml)
- [`settings/docx.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/docx.yml)
- [`settings/context.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/context.yml)