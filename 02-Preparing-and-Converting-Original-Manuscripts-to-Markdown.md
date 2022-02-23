Most OER authors are not writing their manuscripts in Markdown (yet!), so we'll need to convert from more common file formats. This page explains Lantern's workflow that will help you convert raw manuscript files from `.docx` or `.odt` to Markdown (`.md`) automatically. But first, you'll need to apply a few style conventions to the original files. You can skip this step if you have markdown files ready to go.  

## Prerequisites

1. A manuscript in `.docx` or `.odt` format. This can be an actual OER in development, or test chapters for the purpose of these instructions. If you need chapters to practice with, visit [our Google drive](https://drive.google.com/drive/folders/1Fl__DhDXDFyoPmwX0CHpfj10qhOY3t0k?usp=sharing) for example documents. 

1. The ability to open the files and apply styles to chapter contents, such as headings. We recommend [Microsoft Word](https://www.microsoft.com/en-us/microsoft-365/word?rtc=1) because of its popularity, but cost-free options like [Libre Office](https://www.libreoffice.org/) or [Google Docs](https://www.google.com/docs/about/) will also work. 

## File Naming and Organization

You can use any word processing software for this step. The goal is to apply certain conventions to your original files in order to make managing edits and production easier in the later stages of development. 

We recommend you organize each chapter or section of your project in it's own separate file. This is not required but can be very helpful in book-length works. To make things easier, we recommend separating each chapter as files using the following naming convention:

| Naming Convention              | Example                  |
|--------------------------------|--------------------------|
| `[number]-[chapter-name].docx` | `010-introduction.docx`  |

Lantern's conversion process between `.docx` and `.md` will retain the file names and, ultimately, the chapter order. We recommend padding your chapter numbers with a trailing `0` so that you have some flexibility with inserting new chapters at a later stage without renaming all of the files. 

- **Task:** Create a folder on your computer that contains all of your original manuscript files organized into separate files. 

> This might involve taking a large `.docx` file and creating several new files by copying and pasting the content from chapters or sections. **Always keep a backup copy of the original manuscript file you got from the authors!**

Your new folder should contain files that look something like this:

```
001-preface.docx
010-introduction.docx
020-theory.docx
030-data.docx
040-methods.docx
050-discussions.docx
060-large-samples.docx
070-small-samples.docx
080-computational-research.docx
090-new-directions.docx
100-conclusion.docx
990-appendix.docx
```

## Applying Styles

Word processing formats like `.docx`, `.odt`, or `.rtf` can be problematic for digital production and archiving. Editors like Microsoft Word and Google Docs obscure the semantic elements of the document. Word processing formats like `.docx` risk becoming obsolete over time. 

For example, a Microsoft Word document might visually display a subheading using centered horizontal alignment and a bold typeface. While sighted people may be able to understand this as a heading, screen-readers wouldn't be able to distinguish it from any other paragraph in the document. Document markup identifies semantic elements explicitly through the use of tags. 

> The idea is to identify logical structures in your document (a title, sections, subsections, footnotes, etc.), mark them with some unobtrusive characters, and then “compile” the resulting text with a typesetting interpreter which will format the document consistently, according to a specified style. ---Dennis Tenen and Grant Wythoff, "[Sustainable Authorship in Plain Text using Pandoc and Markdown](https://programminghistorian.org/en/lessons/sustainable-authorship-in-plain-text-using-pandoc-and-markdown)"

We recommend applying standardized styles to some elements of your chapters before adding them to your project repository. Styles provide visual structure to the text, and they also add semantic elements on the backend that can be more easily converted into Markdown format. Applying styles will help to make your final OER accessible to everyone.

### When to Apply Styles

Use styles for the following content types:

- Chapter titles
- Section/subsection Headings
- Paragraphs

Use Word's native formatting tools for the following:

- Footnotes & endnotes
- Bulleted lists
- Italics and bold
- Block quotes

## Adding a title, subtitle, and headings

1.  Open the `.docx` file in Word and highlight the text you want to format.
2.  Either right click to select **Styles** or use the toolbar **Styles** option to select the relevant style for your content.

When selecting headings, the structure should follow the logic of the content. Chapter titles and headings will eventually become the table of
contents for your book. Here are some basic definitions and pointers:

-   **Heading 1**: use this style for title of the chapter. Only one Heading 1 may be used per chapter.
-   **Heading 2:** the next level down, this is a major section heading. There can be as many Heading 2s as there are major sections in your
    chapter or book.
-   **Headings 3:** this is a subsection of Heading 2. You may continue with additional headings as needed up to heading 6. Headings beyond
    6 are not supported in PDFs or webpages.

Headings should be properly nested, and should not be placed out of order (for example, use heading 3 only after you've already used heading 2).

For more information on building document structure with headings, visit the [WebAim's Semantic Structure guide](https://webaim.org/techniques/semanticstructure/).

## Adding images

Instead of embedding images within Word documents, we recommend adding the image files to a specific folder and referencing the file name within the document. 

For now, you can use placeholder text within your Word document so you know where the images will eventually be placed. Here's a sample placeholder text you can use:

```
[INSERT IMAGE: "(caption)" filname.jpg]
```

>**Additional Resources:**
>-   [Microsoft Word Documentation on Styles](https://support.microsoft.com/en-us/office/apply-styles-f8b96097-4d25-4fac-8200-6139c8093109)
>-   [Understanding Document Accessibility](https://pressbooks.library.ryerson.ca/docs/) by The
    Chang School, Ryerson University

## Converting to Markdown

Lantern will convert your properly formatted `.docx` files to Markdown. You will first need add your files to the `original/` folder in your Lantern project. At the end of this process, you will have new files ready in the `text/` folder. Your original files in the `original/` folder will remain intact. 

- Go to your repository home page and click on the folder called "original"
- In the "Add files" drop-down menu, select "Upload files"

![Screenshot of the upload files option in the GitHub web interface](https://user-images.githubusercontent.com/24395592/151713153-e6e07215-7870-4806-894e-2e15cff49b7a.png)

- Upload one or more of the `.docx` or `.odt` manuscript files from your computer

_To save these files to your repository, we will need to create a commit._

- Near the bottom of the page, there is a form you can fill out to create a commit.

![Screenshot of commit changes form](https://user-images.githubusercontent.com/24395592/151713208-eb0af7e4-26da-411a-8930-384288c059f2.png)

- Click on the green "Commit changes" button

> Every commit requires a _commit message_, which is note to your self and your collaborators explaining the reason for the commit. GitHub automatically fills this message with "Add files via upload" but you can change this to be more descriptive.

By committing manuscript files to your repository, GitHub will run a script that converts them to markdown files and adds them to the `text/` directory. The action takes a minute or two to complete. You can now edit any of these files to make sure they are formatted correctly. 

> CAUTION: You really only want to do this **once**. If you update a file in the `original/` folder, the conversion process will run again, possibly overwriting markdown files in your `text/` folder.

**CONGRATS! You now have markdown files ready for production formatting.**