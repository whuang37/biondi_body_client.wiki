![The Main Screen](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/grid_window.png)
***
The main screen is the home where you will do most of your annotation work. There are many different function in and around the screen that may prove useful in your work.

# The Grid File Image
<br><br>
![The Grid File Image](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/main_window_image.png)
<br><br>
The first thing you might notice on this screen is the large image in the center. This is the grid file image entered when initiating a case which can be marked up and annotated as you work. **Right Click** on any position in the image to create a [marker](https://github.com/whuang37/biondi_body_client/wiki/Marker-Popup).

## Grid Markers
<br><br>
![Grid Marker](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/gridmarker.png)
<br><br>
As you work, you may notice grid markers popup where you right-clicked and saved a body. These mark the position of where you recorded a body. Click on one to open the image viewer and take a closer look at that body's information and images.

# The Grid Jumper
<br><br>
![Grid Jumper](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/grid_jumper.png)
<br><br>
The next thing you might notice on this screen is the bottom gray bar colloquially known as the **Grid Jumper**. The Grid Jumper is essentially a navigation tool and tracking tool built into the main window. As you navigate your Imaris image, you may be tempted to record whichever bodies you see first. In order to remove this bias, the lab has created a basic algorithm to randomize the different grids of the image. Click the **Jump to** button to go to that particular grid and begin annotating. When finished with a grid, check the **Finished* *checkbox and click either the right arrow to go to the next grid. If you want to revisit a previous grid, hit the back button. Follow the order of the grid jumper exactly to ensure no bias.

### The Grid Jumper Algorithm 
Grids are split up into 4 distinct groups as seen here:
```
        self.set1a = ["A", "C", "E", "G", "O", "Q", "S", "U", "c", "e", "g", "i", "q", "s", "u", "w"]
        self.set1b = ["I", "K", "M", "W", "Y", "a", "k", "m", "o"]
        self.set2a = ["B", "D", "F", "P", "R", "T", "d", "f", "h", "r", "t", "v"] 
        self.set2b = ["H", "J", "L", "N", "V", "X", "Z", "b", "j", "l", "n", "p"] 
```
Each one of these arrays are then randomized and appended to each other to create the final grid list.

## Coordinates
On the top left corner of the grid jumper you can see a set of coordinates. This is the position of your mouse in relation to the grid file on the screen above. This may be helpful if you have to find a certain body later.

## Bodies Annotated
On the top right corner of the grid jumper, there is a counter of the number of bodies annotated. Use this to keep track of where you are. Remember, at 300 bodies you can finish the grid you are currently on and complete the case.

# The Toolbar
<br><br>
![Toolbar](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/toolbar.png)
<br><br>
At the top of the screen a series of dropdown menus are arranged in a toolbar. 

## File
<br><br>
![File Menu](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/file_menu.png)
<br><br>

### Open New Folder
Opens a new case to switch through different analyses if necessary.

### Export images
<br><br>
![Exporting Images](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/export_images.png)
<br><br>
- **Case Name:** Enter the name of the case (ex. UCI-26-18_Other.1_WH)
- **Folder Path:** Enter a new empty folder where all the exported files will be saved.
Images in the case folder are not actually usable and shareable as the annotations and screenshots are saved separate. **Export Image** merges both of those images into one image and saves this into a new image. Two .csv files will also be created with information on all your annotated Biondi bodies and your particular grid sequence.

### Exit
Quits the program.

## Edit
<br><br>
![edit_menu](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/edit_menu.png)
<br><br>

### Add Ignored Marker
Clicking this options turns your cursor into a cross. When clicking the main image window, you can add a large **X** to signify that a structure is not a Biondi body and should not be annotated.

## View 
<br><br>
![View Menu](https://github.com/whuang37/biondi_body_client/blob/master/screenshots/view_menu.png)
<br><br>

### Open Image Viewer
The [Image Viewer](https://github.com/whuang37/biondi_body_client/wiki/The-Image-Viewer) is a specialized photo viewer where you can view bodies that you previously annotated.
### Set Window to Original Size
Restores the main window to its original dimensions.

### Show Grid
Disables or enables the grid in the main window's image.

### Show Letters
Disables or enables the letters in the main window's image.

### Show Ignored
Disables or enables the ignored markers if any have been placed.

### Show Bodies
Filters the markers on the main window's image to show only certain morphological categories.

### Show Secondary
Filters the markers on the main window's image to show only bodies with certain footnote markings.

