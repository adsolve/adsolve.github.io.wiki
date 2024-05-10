## About
Most parts of the website contain content that can be updated via editing the data files. If they are not described on this page, you will need to update the actual code, most likely `_includes/main.html`. For such changes, it is strongly recommended that you test the website locally first via `jekyll serve`.

## Overview of repository structure
The most important folders to maintaining website content are:
* `_data/` - contains configuration files for partners and consortium team members
* `assets/img/` - contains images
* `other_data/` - contains news/events, publications/software, textual content for each work stream

## How to change
### the background image in "Home"
* Update `assets/img/home-bg.jpg`.

### the website logo on the top left corner of the screen
* Update `assets/img/logo.png`.

### the institution logos of the consortium members
1. Go to `_data/people.yml`. Check the filename of the institution you wish to update.
2. Find the corresponding image under `assets/img/team`. 
3. Update the image and make sure the filename matches what was in `people.yml`. 

### the image in the "About" section
* Update `assets/img/about1.jpg`

### the partner logos
1. Go to `_data/partners.yml`. 
2. If adding a partner, follow the same format as the existing data to include a "name" and "image_filename" attribute. Make sure the logo with the corresponding filename is placed in `assets/img/partners`.
3. If changing the logo of an existing partner, find the expected filename, and update the image under `assets/img/partners`.

### the work streams
1. Go to `other_data/work_streams/`
2. Find the corresponding work stream section e.g. `ws1.md` is a markdown file for work stream 1.
3. Edit the markdown file.
Note that only existing work streams (1-5) are supported. Adding/removing work streams will involve actually changing the website code.

### the consortium team profiles
1. Go to `_data/people.yml`. 
2. To add a new member, follow the existing data and create a new field under the correct category. If there is a profile image, place it in  `assets/img/partners`, making sure the filename matches with what is in the `.yml` file. Otherwise a placeholder will be used.
3. To update information for an existing member, edit the field directly and/or update the corresponding image in `assets/img/partners` directly. 

### news and events
* Go to `other_data/news.yml` and add/modify entries strictly following the existing format.
> Note: **for filtering to work properly, the accepted categories are "news" and "event"**. Event is singular. 

The website will handle sorting entries in chronological order, so no need to explicitly sort the entries.

### publications and software
> As of now (10 May 2024) this feature is not yet on main, but there will be support in the future (see the respective branch).
* To add/modify entries, go to `other_data/outputs.bib` and edit the bibtex. 
* IMPORTANT:
  - If there is an online PDF associated with the output, include the URL in the field "url".
  - If there is code associated with the output, include the URL in the field "codeurl".
  - The website separates publications from software by looking at the bibtex entry type. Make sure everything under software has type misc (i.e. bibtex starts with `@misc{`) and publications start with something else (`@book{`, `@journal`, `@inproceedings{`, etc) 

## Finally
Once you make the above changes, save them (commit them and push the changes to main). Successful changes should be shown [here](https://github.com/adsolve/adsolve.github.io/actions). 