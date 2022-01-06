This repository is setup as a template for using GitHub as a publishing platform and content management system for your OER project. This tutorial will walk you through the steps of copying the template to your GitHub account in order to create an online workspace for your project.

## Create Your Online Workspace

_If you're new to GitHub, we recommend [this video](https://youtu.be/YPo1nlT2XMg) that introduces the interface and key concepts._

- Create a [GitHub](https://github.com) account. Login to your account
- Visit [https://github.com/nulib-oer/lantern](https://github.com/nulib-oer/lantern)
- Click the green "Use This Template" button. This brings you to a "Create a new repository" form 
- Enter a repository name for your project. Use a lowercase letters and hyphens instead of spaces (e.g. `your-awesome-oer-project`). This name will become part of your site's URL:

> _Example: `https://USERNAME.github.io/REPOSITORY-NAME` where `USERNAME` is your GitHub username._

- Most users should choose "Public" repository. In order to use GitHub's free web hosting service for your final OER project, you must create a public repository unless you upgrade to a paid account.
- Leave the "Include all branches" option unchecked; you only want the `main` branch
- Click on the green button "Create repository from template." This will take you to your new repository

## View Your Repository Files and Folders

Your new repository comes with a few files and folders you'll be using to add and edit your manuscript content. Here is an explanation for each top-level directory and file.

### Files

- `metadata.yml`: This file contains a minimal amount of bibliographic metadata for your project. You can add more metadata as your project grows.
- `references.bib`: This file can be populated with bibliographic reference entries formatted in either [BibTeX](http://www.bibtex.org/) or [BibLaTeX](https://en.wikibooks.org/wiki/LaTeX/Bibliographies_with_biblatex_and_biber), which are common export formats available from Google Scholar or most reference management software.
- `README.md`: A basic description file explaining the purpose and usage of the repository files.
- `LICENSE`: A copyright and licensing file for the code used in Lantern.
- `lantern.sh`: The main [Bash](https://www.gnu.org/software/bash/) script for Lantern that brings everything together to process and create your project's publication outputs. 

### Folders

- `text/`: Store your project's content files in Markdown format, such as chapter files. Every `.md` file in this folder will be included in your publication. You can create a subdirectory called "drafts" to store `.md` files that will **not** be included in the publication.
- `templates/`: Contains template files for each publication format. You can edit these files if you want to change, for example, the markup used for the HTML outputs.
- `settings/`: Contains [Pandoc Default settings](https://pandoc.org/MANUAL.html#default-files) and options for specifying how Pandoc should handle the input and output files, including things like PDF page settings and default labels (e.g. "Contents").
- `lib/`: Contains technical files required by Lantern to process your project's output formats, such as scripts, styles, and dependencies.
- `.github/workflows`: Do not edit these files unless you know what you are doing. They contain instructions for running [GitHub Actions](https://github.com/features/actions) whenever a file in your repository is updated, such as rebuilding your publication outputs. 