Lantern is provided as a free GitHub template repository with all of the processing provided by GitHub Actions, but you are also able to run Lantern on your own computer. Here's a quick guide for anyone who's ready to get started on their own. Beginners using Windows computers are recommended to follow the [optional set-up](#optional-windows-set-up) instructions below.

## Required Software

- A text editor (e.g. [Visual Studio Code](https://code.visualstudio.com/))
- [Pandoc](https://pandoc.org/): a universal document converter
- [PagedJS: Command line version](https://pagedjs.org/documentation/2-getting-started-with-paged.js/#command-line-version) (which itself requires [nodejs](https://nodejs.org/en/) and [npm](https://www.npmjs.com/)): for generating PDFs
- (Windows only) [Git Bash](https://gitforwindows.org/): for running bash scripts and a few [GNU](https://www.gnu.org/) utilities

### Optional Software

- [Pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/): a pandoc filter for numbering figures, equations, tables and cross-references to them.
- A [LaTeX distribution](https://www.latex-project.org/get/#tex-distributions): for LaTeX/PDF typesetting and generation (we like [TinyTeX](https://yihui.org/tinytex/))

### Get the Template

- Download a copy of the [template repository](https://github.com/nulib-oer/lantern) via `git clone` or as a `.zip` archive.
- Open the repository folder in your terminal
- Test the sample outputs: `$ bash lantern.sh`
    - This will use the sample content in the `text` directory and the default settings to build a website, PDF, EPUB, DOCX, and LaTeX editions of a textbook in the `public` directory.
- The terminal will return errors if you're missing any required software in your `PATH`
- If you don't see errors, you can open the `public` directory to see the sample outputs.

If everything seems to work, you can delete or edit any of the files in the `text` directory. 

### Adding your Content

Your new repository comes with a few files and folders you'll be using to add and edit your manuscript content. All of these files and folders are contained in the `source` directory. These are the **only** files and folders you will need to edit to use Lantern for your textbook project.

- `text/`: This folder contains the textbook chapter files

- `preprocess/`: If you add `.docx`, `.odt`, or `.tex` files to this folder, you can run `bash lantern.sh preprocess` to automatically convert these files to Markdown and add them to the `text/` folder

## Build Commands

- `bash lantern.sh convert_to_markdown`: converts `.docx`, `.odt`, and `.tex` files found in the `preprocess` directory to markdown format and places them in the `text` directory. You will need to create the `preproces` folder and add files to it before using this command.

- `bash lantern.sh pdf`: Creates a PDF with Pandoc and [PagedJS](https://pagedjs.org/)

- `bash lantern.sh html`: Creates the web version of the textbook (an `index.html` file for your textbook homepage and `.html` files for each chapter).

- `bash lantern.sh epub`: Creates an EPUB of the textbook. This file can be used with e-book readers.

- `bash lantern.sh docx`: Creates a Microsoft Word version of your textbook with images embedded in appropriate places throughout the text. This file can be edited by other instructors interested in reusing or remixing the textbook content using Microsoft Word or other word processing software.

- `bash lantern.sh oai`: Creates an OAI-PMH file (`oai.xml`) in the `public` folder for harvesting in library cataloging systems.

- `bash lantern.sh markdown`: Creates a markdown file (`.md`) for your textbook. 

- `bash lantern.sh`: Builds the HTML output, but you can change add more output formats by editing [the output_format function](https://github.com/nulib-oer/lantern/blob/e6e2f0b9af7fb17c12d7fc66f8a35f7b5a24145c/lantern.sh#L11) in `lantern.sh`. Just remove the `#` before `pdf`, `epub`, `docx`, etc.

- `bash lantern.sh server`: Can be used for developing the web version of the textbook locally. It requires Python 3.x for using the `http.server` module. The development version of the textbook will be available at http://localhost:8000

- `bash lantern.sh reset`: Will delete the `_temp` and `public` directories that are generated when building the output formats. Think of this as a fresh start.

## Optional Windows Set-up

### Installation Requirements

These instructions will help you get started with Lantern quickly. These instructions assume no prior experience with command line programs.

- Download and install [Visual Studio Code](https://code.visualstudio.com/)
- Download and install [Scoop](https://scoop.sh/), a command-line installer for Windows. 

Open PowerShell on your computer (Press the Windows key, search for "PowerShell", then select the **Windows PowerShell** app) and run this command in the window: 

```
iwr -useb get.scoop.sh | iex`
```
Please refer to the [Scoop](https://scoop.sh) website for more information.

Once you have Scoop, you can install the rest of Lantern's required software by running these commands in PowerShell:

_Install [Git](https://git-scm.com/) and [Git Bash](https://gitforwindows.org/)_

```
scoop install git
```

_Install [Pandoc](https://pandoc.org)_

```
scoop install pandoc
```

_Install [pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/)_

```
scoop install pandoc-crossref
``` 

_Install the Long-Term Support version of NodeJS (16.14.0) and `npm`, the NodeJS Package Manager_

```
scoop install nodejs-lts
```

_Install the command-line version of [PagedJS](https://pagedjs.org/documentation/2-getting-started-with-paged.js/#command-line-version)_
 
```
npm install -g pagedjs-cli pagedjs
``` 

> PDFs are generated by Lantern using PagedJS, which transforms HTML documents to PDF. Lantern provides HTML templates and configurations for styling PDF using this method. If you prefer to typeset your PDFs with LaTeX, you will need a LaTeX distribution on your computer. We recommend [TinyTex](https://yihui.org/tinytex/). You can install TinyTeX with Scoop by running this command: `scoop install tinytex`

You can now close your PowerShell window. From now on, Lantern will need the Git Bash terminal. To open Git Bash, click on the Windows key, search for "Git Bash", then select the "Git Bash App".

### Example Project Set-up

_Open Git Bash. You will be in your user's "home" directory. You can view the path to your current directory:_

```
pwd
``` 
_To change directories into your "Documents" folder, run:_

```
cd Documents
```

_Let's make a new directory for your lantern projects:_

```
mkdir lantern-projects
```

_Now let's move into that directory:_

```
cd lantern-projects
```

_Suppose you want to start a new project about statistics. Let's use the Lantern template repository on GitHub to create a new folder on our computer for our statistics OER project (replace "statistics" in the following command with whatever project name you want):_

```
git clone https://github.com/nulib-oer/lantern.git statistics
```

_Now, let's move into the new project directory:_

```
cd statistics
```
_View the contents of this folder:_

```
ls
```

_To build the sample HTML output, run:_

```
bash lantern.sh
```

The output HTML files of the project will be in the `public` folder. You can now open this folder with Visual Studio Code to edit the files and add your content.