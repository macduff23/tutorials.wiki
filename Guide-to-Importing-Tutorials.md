Importing tutorials from the Hortonworks site (or anywhere) can be a bit finicky sometimes. The following a list of steps I use to take a tutorial from HTML and as quickly as I can, convert it to Markdown.

## Pre-Requisites

- [Adobe Brackets](http://brackets.io) Installed on your machine
- Some knowledge of Regex
- Some knowledge of HTML
- How to use DevTools (Chrome, Firefox, etc..)

## Outline

- Copy the HTML
- Convert the HTML to Markdown
- Cleanup the HTML
- Copy the images
- Fix image links

### IMPORTANT

If you haven't already, **create an issue** for the tutorial you're about to import and make sure you tag it with the "import tutorial" tag.

Next, you're going to want to **create a branch** for your tutorial. Make sure to create the branch off of `hdp`/`hdf` (or other branch depending on tutorial) to ensure you're getting the right tutorials.

### Step 1 - Copying the HTML

Head over to the tutorial's site page. Open up your web browsers developer tools. Search for the DOM element which is the parent of all of the tutorial's HTML content. Do a copy (CMD-C, Ctrl-C, depending on OS).

### Step 2 - Converting the HTML to Markdown.

Using [domchristie's fabulous to-markdown tool](https://github.com/domchristie/to-markdown) we're going to paste our copied HTML straight to the page here:

- [https://domchristie.github.io/to-markdown/](https://domchristie.github.io/to-markdown/).

Remove any parent HTML tags and don't worry too much about how the markdown looks. We'll clean it up in the next step.

But wait! Don't get rid of all that HTML text just yet. We're going to need it in a later step. Paste it to a notepad temporarily. You don't need to save the file.

### Step 3 - Cleaning up the HTML

Open up [Adobe Brackets](https://brackets.io) and  create a new markdown document. Make sure it is saved in the proper location in the repository. 

Now you're going to need to get rid of a lot of pesky tags. Regex can make this part very easy.

To get rid of all `span`s for example, I use the following:

1. CMD-Alt-F (or Ctrl-Alt-F) for a Find-and-Replace tool
2. Make sure the Regex box is checked/highlighted. Paste `</?span.*?>`. This will highlight all span tags within the document
3. Furiously click **Replace** or use Bracket's built-in **Batch Replace**.

You can continuously do this for other tags which might still be present.

There is a bit of manual labor here, but with the help of Brackets and regex it usually only takes 5-10 minutes to clean everything up to make well-formatted markdown.

### Step 4 - Copy the Images

This part is somewhat of a nuisance, but should not take long. Make sure you've committed the rest of your work and open up the tutorial on this GitHub repo. Copy the HTML the same way we did before (Except this time from the github site), then use the `util` folder and open up the `importer.html` page. Paste the HTML you just copied into this page. 

It should end up giving a list of links for every image. Click each link to download all of the images. Then move all of those downloaded images to their new folder in `/assets/{version}`. 

Finally you'll need to open up the tutorial's markdown document and use the find-and-replace tool again to replace all of the images links to ones that a relative to the repo.

Once that's done you've finished! Congrats you've imported a tutorial.


Now you'll just need to commit all of your changes and submit a pull request.
