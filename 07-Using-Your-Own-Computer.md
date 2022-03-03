Lantern is provided as a GitHub template repository with all of the processing provided by GitHub Actions, but you are also able to run Lantern on your own computer. This is **highly** recommended if you plan to make any edits to the _templates_ or would like to quickly _preview_ your project as you make changes. Here's a quick guide for anyone who's ready to get started on their own. _[Skip ahead if you just want to know the software requirements](#required-software)_

> This guide assumes you have already completed the [initial project setup tutorial](https://github.com/nulib-oer/lantern/wiki#tutorial-set-up-your-project) and have your own Lantern project ready on your GitHub account.

## Windows Desktop Setup Tutorial

These instructions assume no prior experience with command line programs. _Skip ahead if you're looking for macOS instructions._

### Install Software

- Download and install [Pandoc](https://pandoc.org)
- Download and install [Visual Studio Code](https://code.visualstudio.com/)
    - This is recommended; you can use any text editor
- Download and install [Windows Terminal](https://aka.ms/terminal)
    - This is recommended; you can use any Bash emulator

#### Install PagedJS

This is a tool that will convert HTML files to PDF using CSS rules. Lantern uses PagedJS to generate PDF because HTML and CSS is more widely known and easier to use than LaTeX.

- Visit the [NodeJS website](https://nodejs.org/en/) and download the LTS version (16.14.0). This is a JavaScript runtime we'll need to install [PagedJS](https://pagedjs.org/).
- Install NodeJS using the installation wizard, accepting the default settings.
- Open a Windows Terminal (Press the Windows key, search "Terminal")
    - If you see an error that says something like "npm" is not recognized. Close, then re-open Windows Terminal, and try again. It's possible we need to restart the terminal for NodeJS commands to work.

```
npm install -g pagedjs-cli pagedjs
```

#### Download and Install Git

- Downloadn and install [Git](https://git-scm.com/download/win), using the default settings, **except:**
    - Check the box for "(NEW!) Add a Git Bash Profile to Windows Terminal"
    - Select "Use Visual Studio Code as Git's Default editor"
    - Select "Override the default branch name for new repositories"
        - This is in-line with GitHub's default branch name: `main`
    - Select "Checkout as-is, commit Unix-style line endings"

#### Download and Install GitHub Desktop

- Download and install [GitHub Desktop](https://desktop.github.com)
- In GitHub Desktop, sign in with your GitHub.com credentials

You can clone (i.e. download) any repositories you started on GitHub, or you can start a new Lantern project.

To start a new Lantern project:

- Go to the "Let's get started" page or select "Find" --> "New repository..." in the menu bar
- Select the URL tab, then enter: `nulib-oer/lantern`
- The default name for this repository on your computer will be "lantern", but you can name this something more specific to your project by editing the "Local path" field and entering the name of your project
    - Repositories are folders on your computer. It is recommended you use all lowercase letters and separate words with a hyphen, such as "new-lantern-demo-project"
- Click on "Clone"

#### Download and Install pandoc-crossref

[Pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/) is a filter that handles the linking between equation, table, and figure references. This is an optional program, but is useful for any STEM-related projects.

There's no "easy" way to install pandoc-crossref, unfortunately. You can visit the [releases](https://github.com/lierdakil/pandoc-crossref/releases/) page on GitHub, download the file labeled `pandoc-crossref-Windows`, extract the file contents on your computer using [7zip](https://www.7-zip.org/) or any file archiving compression tool to a secure folder on your machine, then add executable to your `%PATH%` variable. 

If you're not sure how to do this, there's a semi-easy way using a command-line package manager called [Scoop](https://scoop.sh):

- Open PowerShell on your computer (Press the Windows key, search for "PowerShell", then select the **Windows PowerShell** app; or open a PowerShell tab using Windows Terminal) and run this command in the window: 

```
iwr -useb get.scoop.sh | iex
```

- Install [pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/):

```
scoop install pandoc-crossref
``` 

### Install Required Software on macOS

_Coming soon..._

## Adding your Content

Your new repository comes with a few files and folders you'll be using to add and edit your manuscript content. All of these files and folders are contained in the `source` directory. These are the **only** files and folders you will need to edit to use Lantern for your textbook project.

- `text/`: This folder contains the textbook chapter files

- `original/`: If you add `.docx`, `.odt`, or `.tex` files to this folder, you can run `bash lantern.sh convert` to automatically convert these files to Markdown and add them to the `text/` folder

### Download Your Project from GitHub

Since you've already set up a Lantern project on GitHub, you will want to have a local copy on your computer.

- Open Git Bash. You will be in your user's "home" directory. You can view the path to your current directory:

```
pwd
``` 

- To change directories into your "Documents" folder, run:

```
cd Documents
```

- Let's make a new directory for your lantern projects:

```
mkdir lantern-projects
```

- Now let's move into that directory:

```
cd lantern-projects
```

Your project on GitHub has a URL that looks something like `https://github.com/USERNAME/PROJECT-NAME`. You can download your project using the `git clone` command, which not only downloads a copy of your project but also let's you track and sync changes between your local copy on your computer and your remote copy on GitHub. 

- Download your project with this command, adjusted with the URL to your project (be sure to include the `.git` at the end of URL):

```
git clone https://github.com/USERNAME/PROJECT-NAME.git
```

- Now, let's move into the new project directory (swap "PROJECT-NAME" with the name of your project):

```
cd PROJECT-NAME
```

- View the contents of this folder:

```
ls
```

- To build the sample HTML output, run:

```
bash lantern.sh
```

The output HTML files of the project will be in the `public` folder. You can now open this folder with Visual Studio Code to edit the files and add your content.

## Starting from Scratch: Using Lantern without GitHub

- Your terminal ("Git Bash" on Windows). You will be in your user's "home" directory. You can view the path to your current directory:

```
pwd
``` 

- To change directories into your "Documents" folder, run:

```
cd Documents
```

- Let's make a new directory for your lantern projects:

```
mkdir lantern-projects
```

- Now let's move into that directory:

```
cd lantern-projects
```

_Suppose you want to start a new project about statistics. Let's use the Lantern template repository on GitHub to create a new folder on our computer for our your project (replace "my-project" in the following command with whatever project name you want):_

```
git clone https://github.com/nulib-oer/lantern.git my-project
```

_Now, let's move into the new project directory:_

```
cd my-project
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

If everything seems to work, you can delete or edit any of the files in the `text` directory. 

## Required Software

- [Pandoc](https://pandoc.org/): a universal document converter
- [PagedJS: Command line version](https://pagedjs.org/documentation/2-getting-started-with-paged.js/#command-line-version) (which itself requires [nodejs](https://nodejs.org/en/) and [npm](https://www.npmjs.com/)): for generating PDFs
- (Windows only) [Git Bash](https://gitforwindows.org/): for running bash scripts and a few [GNU](https://www.gnu.org/) utilities

### Optional Software

- [Python v3.x](https://www.python.org/): for running a local web server for development purposes (useful for styling and previewing HTML)
- [Pandoc-crossref](https://lierdakil.github.io/pandoc-crossref/): a pandoc filter for numbering figures, equations, tables and cross-references to them.
- A [LaTeX distribution](https://www.latex-project.org/get/#tex-distributions): for LaTeX/PDF typesetting and generation (we like [TinyTeX](https://yihui.org/tinytex/))