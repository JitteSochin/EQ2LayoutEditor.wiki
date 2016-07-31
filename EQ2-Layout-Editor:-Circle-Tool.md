# Circle Tool
The circle tool allows you to generate circles, spirals, ovals. To start, you need to know where the center of your circle is going to be. You can use the in-game location for that.
![Your Location](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/Location_zpshe31yjm0.png)  
This shows me at 1.92, -2.00, 0.72 (X, Z, Y)  
For simplicity, I'm going to center that out at 0.00, -2.00, 0.00

## Building the circle
### Set your variables.  
- Center X, Center Z, Center Y
 - This is the /location of the center of your circle. 
- X Radius 
 - How big the circle will be on the X Radius
- Y Radius
 - How big the circle will be on the Y Radius
 - If "Sync" is checked, this will use the value from the X Radius
 - _If X and Y Radius do not equal each other, the Oval utility will be used. This does not allow spirals._
- Ending Z (Spiral)
 - If you are drawing a vertical spiral, how high (or low) will it go?
- Point items to center
 - Adjusts item rotation to point the items towards the center location
- Offset 90 Degrees
 - Use if the items are "Chasing" eachother or if they're not and you want them to.
- Counter Clockwise
 - Draws the circle counter clockwise.  
(Dropdown for plane)
- Z (Draw on Ground)
 - Draws the circle on the ground
- X (Draw on E/W Wall)
 - Draws the circle on the X Axis (Or a wall facing east/west)
- Y (Draw on N/S Wall)
 - Draws the circle on the Y Axis (Or a wall facing north/south)

- Point Tops to Center
 - If the items are drawn on a wall (X or Y axis) this will point the tops towards the center point.
- Spiral
 - From Center (Draws an expanding spiral from the center to the outer radius)
 - From Ground (Draws the spiral from the ground up. Useful for stairs)
- Revolutions
 - If you're spiraling, how many times do you want to twist?

- Start Offset
 - The starting degree of the circle
- Fill
 - How much of the circle is filled.

### Select your items
You can either click and drag on the select column (Very first column before Item Name) or Click and Control Click to select multiple items. I'm going to cover the select and drag.

Select the first item by clicking the select cell  
![First Item](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/circle_start_select_zps3fpvxono.png)

Then drag down to the last item you want in the circle  
![Selected Items](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/circle_end_select_zpssqyzf1lx.png)

Now click Draw Circle
![Draw Circle](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/draw_circle_zpslyr3onyr.png)

Once you load this into the game, it resembles this.  
![Drawn Circle](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/circle_drawn_zps45fmbdib.png)

Changing 
- Spiral to Checked 
 - Setting it to "From the ground" 
- Setting the ending Z to 0 (Starting Z is the center point, in this case, -2) 
- Setting Revolutions to 1

Yields these results.  
![Spiral Staircase](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/spiral_drawn_zps7chkntmz.png)
