# Overview
This page deals with setting up saving and loading for objects in dungeon rooms.

# SaveAndLoad Script
-Insert image here-
The SaveAndLoad autoload script (save_load.gd) is used for both game saving (not important to us at the time) as well as room saving. It includes 3 functions for room saving. The functions are:

**room_save(room_id):**
This function takes in an ID as a parameter which is used to make a unique save file. It first checks if a directory called **temp** exists, creating it if it doesn't, and then makes an array of SavedData before calling **on_save_game** on every object that will be saved. The functionality of this will be explained in the **Saving A Room** section below. Once it has collected saves from every specified object into the **saved_data** array, it attaches the unique ID and uses the built-in Godot ResourceSaver to create a .tres in the temp folder.

**room_load(room_id):**
This function takes in an ID as well. It then checks to see if a file exists with the given unique ID, if not it calls return. If it does exist, it loads the saved data from the file into a new variable before calling **on_before_load_game** on every object. This function is the same for every object. It simply removes itself as a child of its parent scene and then queue frees in order to prevent problems with duplicates. Once that has been done, it takes each object and loads its scene as a PackedScene before instantiating it and adding it to Main. From there, it checks to see if the object has an **on_load_game** and calls that if it does. The functionality of the 'on load' will be explained below in **Loading a Room.**  

**delete_room_saves():**
**NOTE: This function doesn't need to be used anywhere else besides the location it is being called now.** The final function is used to delete all of the temporarily saved files. It checks to see if the 'temp' folder exists, opening it if so. It then goes through and deletes every file inside of the temp folder before deleting the folder itself. We cannot use the built-in DirAccess to delete folders that hold files within them which is why we need to delete all of the save files before deleting the folder. If there are any questions on this function let me know, since it isn't necessary I didn't put too much explanation into it.