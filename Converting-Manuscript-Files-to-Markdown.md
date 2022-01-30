Most OER authors are not writing their manuscripts in Markdown (yet!), so we'll need to convert from more common file formats. This page explains Lantern's workflow that will help you convert raw manuscript files from `.docx` or `.odt` to Markdown (`.md`). 

> If you haven't already, please read the "[Before Getting Started](https://github.com/nulib-oer/lantern/wiki/Before-Getting-Started)" section and make sure your manuscript files are in `.docx` or `.odt` format. 

- Go to your repository home page and click on the folder called "original"
- In the "Add files" drop-down menu, select "Upload files"

![Screenshot of the upload files option in the GitHub web interface](https://user-images.githubusercontent.com/24395592/151713153-e6e07215-7870-4806-894e-2e15cff49b7a.png)

- Upload one or more of the `.docx` or `.odt` manuscript files

_To save these files to your repository, we will need to create a commit._

- Near the bottom of the page, there is a form you can fill out to create a commit.

![image](https://user-images.githubusercontent.com/24395592/151713208-eb0af7e4-26da-411a-8930-384288c059f2.png)

- Click on the green "Commit changes" button

> Every commit requires a _commit message_, which is note to your self and your collaborators explaining the reason for the commit. GitHub automatically fills this message with "Add files via upload" but you can change this to be more descriptive.

By committing manuscript files to your repository, GitHub will run a script that converts them to markdown files and adds them to the `text/` directory. The action takes a minute or two to complete. You can now edit any of these files to make sure they are formatted correctly. 