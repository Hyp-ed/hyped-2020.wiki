# Editing and Adding to the Wiki
The wiki is actually just a git repository of markdown files and images that you can clone. This means that everything that can be done with a normal git repo can be done with the wiki, like pushing and pulling, and editing files on your local repo. **All text wiki files must be in markdown!** Other supported markup formats like Textile work too, but markdown is widely used and what people typically are comfortable with. PDFs cannot be uploaded to the wiki (not a supported format and PDF's cannot be edited easily anyways). Images can be uploaded to the wiki to be displayed in markdown files, there is a section below going into more detail.

## Wiki repository structure
Note that although the wiki is just a regular git repo, and thus has normal directories like you would find in any other repo, directory structure **does not** impact how wiki pages are displayed. No matter how wiki markdown files are organized in directories, it is totally irrelevant and GitHub will simply display all markdown files it finds as one long list of pages, as shown in the screenshot.

[[/images/list-of-pages.jpg | height = 200px]]

Directories are good, however, for maintaining general organization within the wiki repo. Do use them if you feel it would aid organization, but remember this has zero impact on how they are displayed on the wiki.

The sidebar, on the other hand, gives the illusion of a directory like structure in the repo. It is actually just another markdown file, named `_Sidebar.md`, which contains an indented list of links to other wiki pages.

[[/images/sidebar.jpg | height = 200px]]

**It is required that you update the sidebar whenever you add or remove (or just want to change it's location in the sidebar) a wiki page.** The sidebar is how we intend for wiki pages to be displayed and discovered. Unfortunately this is not an automated process, and must be done manually (explained in a section further below).

## Adding pages
To start editing a new page, simply click the big green button that says "New Page" in the top right (didn't include a screenshot since the button is everywhere and easy to find). You can of course also just create a new markdown file in your local repo and then push that. As mentioned above, feel free to organize your markdown files in a way that would benefit the organization of the repo, but this will not have an effect on presentation. **You must add a link to your new page to the sidebar manually, explained below.**
