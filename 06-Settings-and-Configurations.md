Lantern provides several files that can be used to adjust the settings and configurations for each output format. 

## Output File Settings

The [`lantern.sh`](https://github.com/nulib-oer/lantern/blob/main/lantern.sh) script includes a settings that govern the actual files that are generated from Lantern. These include:

- `output_filename`: Specify the filename for all output formats, except HTML. Default is `'text'`

- `output_directory`: Specify the directory name to which the output files will be written. Default is `'public'`

### Output Formats

By default, Lantern will only generate an HTML version of your project. You can generate PDF, EPUB, and DOCX versions of your project by editing two files in the repository: [`lantern.sh`](https://github.com/nulib-oer/lantern/blob/main/lantern.sh) and [`settings/config.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/config.yml).

The `output_formats` code block near the top of [`lantern.sh`](https://github.com/nulib-oer/lantern/blob/main/lantern.sh) is a function that calls other functions in the script. Each function represents an output format. By default, only the `html` output format is enabled, while the other output formats are commented out with the hash symbol `#` at the beginning of the line. Remove the hash character `#` to generate more output formats for your project.

```sh
output_formats() {
    html
    #pdf
    #epub
    #docx
}

```

The [`settings/config.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/config.yml) controls the download buttons that will appear on the website for users to access non-HTML versions of your project. Each button requires a `label`, to represent the format, and a `link`, to represent the specific file users will download. You can edit the following YAML block in [`settings/config.yml`](https://github.com/nulib-oer/lantern/blob/main/settings/config.yml):  

```yaml
#download: # full-text outputs
#  - label: PDF
#    link: text.pdf
#  - label: EPUB
#    link: text.epub
#  - label: DOCX
#    link: text.docx
#  - label: LaTeX
#    link: text.tex
#  - label: Markdown
#    link: text.md
#  - label: OAI-PMH
#    link: text.xml
#  - label: Source
#    link: https://github.com/USERNAME/REPOSITORY-NAME
```

Each line begins with a hash symbol `#`. First, delete the `#` character before `download`, then delete the `#` character before each line you want to enable. For example, if you wanted your project website to have download buttons for PDF and EPUB versions, your YAML block will look like this:

```yaml
download: # full-text outputs
  - label: PDF
    link: text.pdf
  - label: EPUB
    link: text.epub
```

Make sure that the filename for the output format matches the `output_filename` setting in [`lantern.sh`](https://github.com/nulib-oer/lantern/blob/main/lantern.sh). The default filename is `text`.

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