Lantern uses Markdown (`.md`) to format and structure the text content of OER projects. Since most authors use word processing software, Lantern provides a method to convert your manuscript files from Microsoft Word (`.docx`)/ Google Doc (`.odt`) formats to Markdown automatically. But first, you'll need to apply a few style conventions to the manuscript files. Of course, you can skip this step if you already have markdown files ready to go.  

## Things You Need

1. A manuscript in `.docx` or `.odt` format. This can be an actual OER in development, or test chapters for the purpose of these instructions. If you need chapters to practice with, visit [our Google drive](https://drive.google.com/drive/folders/1Fl__DhDXDFyoPmwX0CHpfj10qhOY3t0k?usp=sharing) for example documents. 

1. The ability to open the files and apply styles to chapter contents, such as headings. We recommend [Microsoft Word](https://www.microsoft.com/en-us/microsoft-365/word?rtc=1) because of its popularity, but cost-free options like [Libre Office](https://www.libreoffice.org/) or [Google Docs](https://www.google.com/docs/about/) will also work. 

## File Naming and Organization

Each chapter of your project needs to be it's own separate file. To make things easier, we recommend separating each chapter as Microsoft Word files using the following naming convention:

| Naming Convention              | Example                  |
|--------------------------------|--------------------------|
| `[number]-[chapter-name].docx` | `010-first-chapter.docx` |

Lantern's conversion process between `.docx` and `.md` will retain the file names and, ultimately, the chapter order. We recommend padding your chapter numbers with a trailing `0` so that you have some flexibility with inserting new chapters at a later stage without renaming all of the files. 

## Applying Styles

Word processing formats like `.docx`, `.odt`, or `.rtf` are helpful to authors for writing their manuscripts, but can be problematic for digital production and archiving. Editors like Microsoft Word and Google Docs obscure the semantic elements of the document. Word processing formats like `.docx` risk becoming obsolete over time. 

For example, a Microsoft Word document might visually display a subheading using centered horizontal alignment and a bold typeface. While sighted people may be able to understand this as a heading, screen-readers wouldn't be able to distinguish it from any other paragraph in the document. Document markup identifies semantic elements explicitly through the use of tags. 

> The idea is to identify logical structures in your document (a title, sections, subsections, footnotes, etc.), mark them with some unobtrusive characters, and then “compile” the resulting text with a typesetting interpreter which will format the document consistently, according to a specified style. ---Dennis Tenen and Grant Wythoff, "[Sustainable Authorship in Plain Text using Pandoc and Markdown](https://programminghistorian.org/en/lessons/sustainable-authorship-in-plain-text-using-pandoc-and-markdown)"

We recommend applying standardized styles to some elements of your chapters before adding them to your project repository. Styles provide visual structure to the text, and they also add semantic elements on the backend that can be more easily converted into Markdown format. Applying styles will help to make your final OER accessible to everyone.

### When to Apply Styles

Use styles for the following content types:

- Chapter Titles
- Section/ subsection Headings
- Paragraphs

Use Word's native formatting tools for the following:

- Footnotes & endnotes
- Bulleted lists
- Italics and bold
- Block Quotes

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

## Additional Resources

-   [Microsoft Word Documentation on Styles](https://support.microsoft.com/en-us/office/apply-styles-f8b96097-4d25-4fac-8200-6139c8093109)
-   [Understanding Document Accessibility](https://pressbooks.library.ryerson.ca/docs/) by The
    Chang School, Ryerson University