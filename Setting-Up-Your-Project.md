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

## Editing Files

There are two ways to edit files on GitHub using the web interface. Both of these methods will allow you to edit the files in plain-text mode directly using your web browser.

1. Click on the file you wish to edit, then click on the Pencil icon: 

![Edit File Button on GitHub](https://user-images.githubusercontent.com/24395592/148437053-dc32144a-ccc6-4510-832e-c98350114898.png)

2. Use [GitHub's built-in Visual Studio Code](https://github.com/github/dev) text editor by press the `.` key from your repository's homepage:

![Open VS Studio in the Browser on any GitHub repository](https://user-images.githubusercontent.com/856858/130119109-4769f2d7-9027-4bc4-a38c-10f297499e8f.gif)

To exit this editor, click on the "Application Menu"

![Application Menu hamburger icon](https://user-images.githubusercontent.com/24395592/148450246-077b212f-e1f2-4ceb-a6de-f3c08831bb9d.png)

And select "Go to Repository"

![Application menu drop-down options](https://user-images.githubusercontent.com/24395592/148450386-27d44d92-d3c5-4311-9399-7cc0ed141ce7.png)

## Give Your Project a Title

Your final project will need bibliographic metadata in order to be indexed by search engines and library catalogs. Lantern stores metadata about the OER in a YAML file (`metadata.yml`). The information stored in the YAML file will be used to fill the templates for each of the publication formats. If this is your first time encountering YAML, we recommend watching [this short video](https://youtu.be/cdLNKUoMc6c).

- Open the `metadata.yml` file in the online editor using one of the methods described above
- Give your project a title, but changing the text following the `:` on line 3 of the file
- Commit the change to the file so that it save a new version of your project in your repository (you can commit directly to the main branch)

> Hint: YAML needs to be valid, so if you ever hit an error, it's a good idea to check the YAML code you're using with a [YAML validation tool](https://jsonformatter.org/yaml-validator). 

## Set Up Your Project's Website

Your Lantern project is automatically configured to build a website for your project, but you'll need to enable the [GitHub Pages](https://pages.github.com/) service in order for the website to become available.

- Click on the "Settings" tab on your repository

![image](https://user-images.githubusercontent.com/24395592/148438988-18bed12a-2dc1-4132-b8b6-afd80ec4fdbf.png)

- Click on the "Pages" button in the sidebar
- In the "Source" drop-down menu, select `gh-pages`
- Keep the section drop-down menu option as: `/(root)`
- Click save

![image](https://user-images.githubusercontent.com/24395592/148439169-f43b2a1a-eff0-4f93-ba0c-93559f9eb7fe.png)

In a minute or two, your project's website will be available at the URL provided near the top of that page.

> The URL for your website will be generate based on your GitHub username and your project's repository name. For example, if your username is "ma3b3" and your repository name is "lantern-test", the URL for your website will be https://ma3b3.github.io/lantern-test/

## Updating Your Project

There is a subtle difference between "saving" a change and "committing" a change. A "commit" is a snapshot of your **project** the represents a _version_ of it in it's history. Text editors provide a way to save changes to a file; Git provides a way to commit changes to your project's history.

Each update to your project files represents a _commit_. A commit is a snapshot of a repository. Each commit is an opportunity to briefly log the purpose of your changes to the repository, which is helpful for keeping track of the project's development. Whenever you commit a change to any of the files in your project's repository, GitHub will run the Lantern script to automatically regenerate your publication's output formats and update your website. 

> If you accidentally make an error in your code, you will receive a message from GitHub to your email address informing you of the error. It's nothing to worry about; it happens all the time! If the error is something you can't resolve on your own, or you have questions, [let us know by making a post in the Discussion forum](https://github.com/nulib-oer/lantern/discussions).

### Commits using GitHub Web Interface

You can make a commit on your project by editing a file and filling out the form at the bottom of the editor: 

![image](https://user-images.githubusercontent.com/24395592/151009347-2fcb349a-2dac-40aa-9bbf-07bea722e8f0.png)