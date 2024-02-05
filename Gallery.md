# The Gallery
## How Does it Work?
From a high level overview, the gallery is organized by the following structure:
1. A lot of template stuff
2. Page title div
3. Year divs, each containing
   * Year title
   * Button div (JS will write in buttons to this portion)
4. Footer template stuff
5. A ton of JS
   * Contains the gallery list, as well as other info _(Maybe this gets moved to a json file when I find the time)_
   * Create and add buttons to the gallery button div
   * Creates the gallery div (holds title, images, and "Hide" button)
   * Adds a title to the gallery div
   * Adds all of the images to the image div, which is then added to the gallery div
   * Adds "Hide" button to the gallery div
   * By default, all galleries have the class "w3-hide" attached to them
   * Function showgal(name) will replace the "w3-hide" class with "w3-show" on click with the corresponding gallery button
   * Function hidegal(name) will replace the "w3-show" class with "w3-hide" on click with the corresponding "Hide" button

## New Year Divs
Template is included in the gallery.html file at the bottom. Add this to the top of the year divs so that divs appear in chronological order, newest to oldest. Remember to replace ALL XX's with the last 2 digits of the years for the school year (underlined below).
![Screenshot 2024-02-04 160855](https://github.com/purduekkpsi/purduekkpsi.github.io/assets/89819663/e51ba2ee-a139-42bb-b95f-f58f648e7739)

## New Galleries
The system now is a little inefficient, but it works. Add new galleries to the beginning of the lists in the JS, and keep everything in order as you add more information. I'm going to experiment with using a JSON file at some point, so maybe this will be a little different when that happens.
Process for adding a new gallery:
1. Select a shortened name and title for the new gallery, and determine the school year and amount of photos.
2. Append info from step 1. into the lists at the top of the JS script in the HTML document.
3. Add all photos to the static/images/gallery folder using the naming convention name#.jpg, where name is the shortened name and # is the number image, starting from 0 (this is NOT MatLab).
4. Test and revise if necessary

Tips:
- START PHOTO INDEXING FROM 0 (this is NOT MATLAB!)
- Append to the beginning of lists
