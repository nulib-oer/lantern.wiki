Most OER authors are not writing their manuscripts in Markdown (yet!), so we'll need to convert from more common file formats. This page explains Lantern's workflow that will help you convert raw manuscript files from `.docx` or `.odt` to Markdown (`.md`). 

> If you haven't already, please read the "[Before Getting Started](https://github.com/nulib-oer/lantern/wiki/Before-Getting-Started)" section and make sure your manuscript files are in `.docx` or `.odt` format. 

- Go to your project repository and open it using the online VS Code text editor: Press the `.` key on your keyboard.
- Hover your cursor next to the repository name and click on the "New Folder" icon

![image](https://user-images.githubusercontent.com/24395592/148443149-b35e76f4-f02f-40a3-a0b0-8fce2d017163.png)

- Create a new folder in your repository called "manuscript" (all lowercase letters)
- Right-click on the new folder, and select "Upload..."

![image](https://user-images.githubusercontent.com/24395592/148443738-3f7614b2-39a3-4d30-acfe-3e5183ac8359.png)

- Upload one or more of the `.docx` or `.odt` manuscript files

_To save these files to your repository, we will need to create a commit._

![image](https://user-images.githubusercontent.com/24395592/148444094-f5631131-995f-47ba-9aa9-ccc695cd8caf.png)

- In the sidebar, click on the "Source Control" icon
- Enter a brief message in the text bar that describes your change: "Adding manuscript files"
- Click on the check-mark icon to commit the change 

You can toggle back to your files and folders view by clicking on the Explorer icon in the sidebar.

![image](https://user-images.githubusercontent.com/24395592/148444620-425a9213-74c7-4e32-b2c1-5a33d290994b.png)

By committing manuscript files to your repository, GitHub will run a script that converts them to markdown files and adds them to the `text/` directory. The action takes a minute or two to complete. You can now edit any of these files to make sure they are formatted correctly. 