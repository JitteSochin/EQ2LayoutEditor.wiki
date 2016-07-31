![](http://i107.photobucket.com/albums/m294/neocub/LayoutEdit/Wiki/diff_compare_zpsbd7rmw0h.png)

The differential tool is a powerful utility for extensive editing. The tool allows you to compare two files and pick what you want to do with the results. 

### How to use
Save the layout of your house as it stands. We're going to call this file "Original"  
> /save_layout Original


Add some items or move some items around and save the layout again. We're going to call this file "New"


> /save_layout New

Open the differential tool from the file menu.  
Whatever file (if any) that is currently loaded into the layout editor main window will be populated as the Original File. If you've made any changes to this file without saving it, the Differential tool will not see those changes. If this is not the file you want to use for comparison as the original, select a different file using the button next to the file name.  
Click the button next to the new file and select your "New" file

At this point, the editor will do a quick comparison and tell you the results. 
- Keep items that changed [Number of items] 
 - All items that changed will be in the new file created.
 - If you have "Keep all items from the new file" checked, they will already be there.
 - The items will be added to the group "Changed (Date/Timestamp)
- Keep items that are in the original but not the new file [Item Count]
 - Just as it sounds, if the item is in the original but not the new file, Include it.
 - If you have "Keep all items from the new file" checked, they will already be there.
 - The items will be added to the group "Not in New (Date/Timestamp)"
- Keep items that are in the new file but not the original. [Item Count]
 - Just as it sounds, if the item is in the new but not the original file, Include it.
 - If you have "Keep all items from the original file" checked, they will already be there.
 - The items will be added to the group "Not in Original (Date/Timestamp)"

**If both of these items are checked, the files will be merged with bias towards the "New" file. If you only want to edit the new/changed items, uncheck both of these options.**
- Keep all items from the original file
 - This will have all items from the original file in the output
 - If "Keep all items from the new file" is checked and the file exists in both files, the settings from the new file will be used.
- Keep all items from the new file
 - This will have all items from the new file in the output

The layout editor will give you the final item count in green at the bottom. If you change any of the options, that number will not change until "Recompare" is pressed. 

Once you think you have what you need, Press "Save and Close"  
This will open up a dialog for you to choose what the new filename with your options will be. 