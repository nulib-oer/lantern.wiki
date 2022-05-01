Lantern applies **[minimal computing](https://go-dh.github.io/mincomp/about/)** techniques to OER publishing practices. We believe that sustainable digital publishing requires minimal technology stacks. 

> "Minimal technology stacks" refers to the intentional constraints around the technology components required for a computing process.  

Our goal is to minimize the technical footprint for digital publishing while maximizing control over the form, content, and distribution of OER texts. 

## Background 

Lantern uses **Markdown** and **YAML** as the source file formats for an OER project. These are non-proprietary _plain text_ file formats. They can be opened and edited using any text editor on any operating system (on Windows, the default editor is [Notepad](https://www.microsoft.com/en-us/p/windows-notepad/9msmlrh6lzf3?activetab=pivot:overviewtab); on macOS, the default editor is [TextEdit](https://support.apple.com/guide/textedit/welcome/mac)). They can also be versioned with [Git](https://git-scm.com/), allowing us to track and log the full history of a project's evolution over time.

### Markdown

Markdown provides many advantages for academic writing, OER production, and preservation: 

> "Markdown is intended to be as easy-to-read and easy-to-write as is feasible. Readability, however, is emphasized above all else. A Markdown-formatted document should be publishable as-is, as plain text, without looking like it’s been marked up with tags or formatting instructions." - [John Gruber](https://daringfireball.net/projects/markdown/syntax#philosophy) (one of Markdown's original creators)

Here's an example of Markdown syntax:

```
# Chapter Title

Introductory paragraph text with **bold** and *italic* text.

## Section Heading

Introductory paragraph for the section. 

Another paragraph, but with a [link to a website](https://example.com).

### Subsection Heading

More content, but in list form:

- list item
- list item
- list item
```

Markdown is useful for digital publishers and preservationists because it is human-readable in its raw form and machine-readable for converting to HTML and dozens of other markup formats. 

> "Plain text files have many advantages over other formats. For one, they are readable on virtually all devices. They have also withstood the test of time better than other file types – if you’ve ever tried to open a document saved in a legacy word processor format, you’ll be familiar with the compatibility challenges involved." - Sarah Simpkin, "[Getting Started with Markdown](https://programminghistorian.org/en/lessons/getting-started-with-markdown)"

Visit the [Markdown Guide](https://www.markdownguide.org/) to view [examples of Markdown's basic syntax](https://www.markdownguide.org/basic-syntax/) or [skip ahead to Lantern's use of Markdown for content](https://github.com/nulib-oer/lantern/wiki/Formatting-Main-Content-with-Markdown).

### YAML

Lantern stores bibliographic metadata in a [YAML](https://en.wikipedia.org/wiki/YAML) file. YAML is a data serialization language, like [JSON](https://en.wikipedia.org/wiki/JSON) or [XML](https://en.wikipedia.org/wiki/XML). If this is your first time encountering YAML, we recommend watching [this short video](https://youtu.be/cdLNKUoMc6c). YAML's syntax is organized in [key-value pairs](https://en.wikipedia.org/wiki/Name%E2%80%93value_pair): 

- the **key** defines the metadata field used by the templates
- the **value** captures the information specific to your project

Here's an example of YAML syntax:

```yaml
title: Lantern
subtitle: An OER Publishing Toolkit
author:
    -   name: Chris Diaz
        affiliation: Northwestern University
    -   name: Lauren McKeen McDonald
        affiliation: Northwestern University
keywords:
    - textbooks
    - oer
    - digital publishing
```

Lantern includes a `metadata.yml` file that is used to store all the bibliographic data for your OER publication.

## Tutorial: Set Up Your Project on GitHub

This tutorial will setup a Lantern project for you, but you will need to refer to the other pages in this wiki to complete a full OER project from manuscript to publication. For now, this will walk you through the steps of copying the template to your GitHub account in order to create an online workspace for your project. _If you're new to GitHub, we recommend [this video](https://youtu.be/YPo1nlT2XMg) that introduces the interface and key concepts._

- Create a [GitHub](https://github.com) account. Login to your account
- Visit [https://github.com/nulib-oer/lantern](https://github.com/nulib-oer/lantern)
- Click the green "Use This Template" button. This brings you to a "Create a new repository" form 
- Enter a repository name for your project. Use a lowercase letters and hyphens instead of spaces (e.g. `your-awesome-oer-project`). This name will become part of your site's URL:

> _Example: `https://USERNAME.github.io/REPOSITORY-NAME` where `USERNAME` is your GitHub username._

- Most users should choose "Public" repository. In order to use GitHub's free web hosting service for your final OER project, you must create a public repository unless you upgrade to a paid account.
- Leave the "Include all branches" option unchecked; you only want the `main` branch
- Click on the green button "Create repository from template." This will take you to your new repository.

### View Your Repository Files and Folders

Your new repository comes with a few files and folders you'll be using to add and edit your manuscript content. Here is an explanation for each top-level directory and file.

#### Files

- `metadata.yml`: This file contains a minimal amount of bibliographic metadata for your project. You can add more metadata as your project grows.
- `references.bib`: This file can be populated with bibliographic reference entries formatted in either [BibTeX](http://www.bibtex.org/) or [BibLaTeX](https://en.wikibooks.org/wiki/LaTeX/Bibliographies_with_biblatex_and_biber), which are common export formats available from Google Scholar or most reference management software.
- `README.md`: A basic description file explaining the purpose and usage of the repository files.
- `LICENSE`: A copyright and licensing file for the code used in Lantern.
- `lantern.sh`: The main [Bash](https://www.gnu.org/software/bash/) script for Lantern that brings everything together to process and create your project's publication outputs. 

#### Folders

- `original/`: Keep your original `.docx`, `.odt`, or `.tex` files in this folder. Lantern will automatically convert these files to Markdown and add them to the `text/` folder for you.
- `text/`: Store your project's content files in Markdown format, such as chapter files. Every `.md` file in this folder will be included in your publication. You can create a subdirectory called "drafts" to store `.md` files that will **not** be included in the publication.
- `images/`: Store your project's image files files in this directory.
- `templates/`: Contains template files for each publication format. You can edit these files if you want to change, for example, the markup used for the HTML outputs.
- `settings/`: Contains [Pandoc Default settings](https://pandoc.org/MANUAL.html#default-files) and options for specifying how Pandoc should handle the input and output files, including things like PDF page settings and default labels (e.g. "Contents").
- `lib/`: Contains technical files required by Lantern to process your project's output formats, such as scripts, styles, and dependencies.
- `.github/workflows`: Do not edit these files unless you know what you are doing. They contain instructions for running [GitHub Actions](https://github.com/features/actions) whenever a file in your repository is updated, such as rebuilding your publication outputs. 

### Editing Files

There are two ways to edit files on GitHub using the web interface. Both of these methods will allow you to edit the files in plain-text mode directly using your web browser.

1. Click on the file you wish to edit, then click on the Pencil icon: 

![Edit File Button on GitHub](https://user-images.githubusercontent.com/24395592/148437053-dc32144a-ccc6-4510-832e-c98350114898.png)

2. Use [GitHub's built-in Visual Studio Code](https://github.com/github/dev) text editor by press the `.` key from your repository's homepage:

![Open VS Studio in the Browser on any GitHub repository](https://user-images.githubusercontent.com/856858/130119109-4769f2d7-9027-4bc4-a38c-10f297499e8f.gif)

To exit this editor, click on the "Application Menu"

![Application Menu hamburger icon](https://user-images.githubusercontent.com/24395592/148450246-077b212f-e1f2-4ceb-a6de-f3c08831bb9d.png)

And select "Go to Repository"

![Application menu drop-down options](https://user-images.githubusercontent.com/24395592/148450386-27d44d92-d3c5-4311-9399-7cc0ed141ce7.png)

### Set Up Your Project's Website

Your Lantern project is automatically configured to build a website for your project, but you'll need to enable both the [GitHub Actions](https://github.com/features/actions) and the [GitHub Pages](https://pages.github.com/) service in order for the website to become available.

#### Enable GitHub Actions

- Click on the "Settings" tab on your repository
- Click on the "Actions" button in the sidebar
- Scroll down to "Workflow Permissions"
- Select "Read and write permissions

![Screenshot of Settings Tab/ Actions View in GH interface](https://user-images.githubusercontent.com/72669024/166161181-7f2ce6bb-2f18-4fd2-bb91-de6c1a5657b5.png)

#### Give Your Project a Title

Your final project will need bibliographic metadata in order to be indexed by search engines and library catalogs. Lantern stores metadata about the OER in a YAML file (`metadata.yml`). The information stored in the YAML file will be used to fill the templates for each of the publication formats. 

- Open the `metadata.yml` file in the online editor using one of the methods described above
- Give your project a title by changing the text following the `:` on line 3 of the file
- Commit the change to the file so that it save a new version of your project in your repository (you can commit directly to the main branch)

> Hint: YAML needs to be valid, so if you ever hit an error, it's a good idea to check the YAML code you're using with a [YAML validation tool](https://jsonformatter.org/yaml-validator). 

#### Enable GitHub Pages

![Screenshot of Settings Tab in GH interface](https://user-images.githubusercontent.com/24395592/148438988-18bed12a-2dc1-4132-b8b6-afd80ec4fdbf.png)

- Click on the "Pages" button in the sidebar
- In the "Source" drop-down menu, select `gh-pages`
- Keep the section drop-down menu option as: `/(root)`
- Click save

![Screenshot of GH Pages Source Directory](https://user-images.githubusercontent.com/24395592/148439169-f43b2a1a-eff0-4f93-ba0c-93559f9eb7fe.png)

In a minute or two, your project's website will be available at the URL provided near the top of that page.

> The URL for your website will be generated based on your GitHub username and your project's repository name. For example, if your username is "ma3b3" and your repository name is "lantern-test", the URL for your website will be https://ma3b3.github.io/lantern-test/

### Updating Your Project

There is a subtle difference between "saving" a change and "committing" a change. A "commit" is a snapshot of your **project** the represents a _version_ of it in it's history. Text editors provide a way to save changes to a file; Git provides a way to commit changes to your project's history.

Each update to your project files represents a _commit_. A commit is a snapshot of a repository. Each commit is an opportunity to briefly log the purpose of your changes to the repository, which is helpful for keeping track of the project's development. Whenever you commit a change to any of the files in your project's repository, GitHub will run the Lantern script to automatically regenerate your publication's output formats and update your website. 

> If you accidentally make an error in your code, you will receive a message from GitHub to your email address informing you of the error. It's nothing to worry about; it happens all the time! If the error is something you can't resolve on your own, or you have questions, [let us know by making a post in the Discussion forum](https://github.com/nulib-oer/lantern/discussions).

#### Commits using GitHub Web Interface

You can make a commit on your project by editing a file and filling out the form at the bottom of the editor: 

![Screenshot of Commit Changes Web Form](https://user-images.githubusercontent.com/24395592/151009347-2fcb349a-2dac-40aa-9bbf-07bea722e8f0.png)

**CONGRATS! You now have your own Lantern project. In the [next section](https://github.com/nulib-oer/lantern/wiki/Preparing-and-Converting-Original-Manuscripts-to-Markdown), you will learn how to prepare manuscript files in word processing format (`.docx`) for conversion to markdown (`.md`).**