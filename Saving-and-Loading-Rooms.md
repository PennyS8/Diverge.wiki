# Overview
This page deals with setting up saving and loading for objects in dungeon rooms.

![SaveAndLoad_Location](https://github.com/user-attachments/assets/1b0827a8-e4bb-4cbb-839f-13302ef02547)

# SavedData Script
This autoload script (saved_data.gd) is used to hold object data. It is a class that extends Resource and has a variety of variables that hold the object's information. If there is something else that you need to save that isn't currently listed feel free to add a new variable for it. You do **not** need to assign a value to every variable upon saving the object, meaning if you don't need to save the 'puzzle_key_id' for example, you do not need to assign anything to that variable. However, it is important to note that every object that is saved **needs** to have a 'position' and a 'scene_path' assigned for later instantiation (this will be explained in the 'SaveAndLoad Script' section for room loading).

# SavedGame Script
**NOTE: This script will most likely not be needed for the demo and doesn't deal with room saving so you can skip this section if you are looking into that specifically.** This autoload script (saved_game.gd) is used for saving the full game. It functions similarly to the SavedData script (it's a class that extends Resource). It saves the player's position, health, as well as an array of SavedData from any saved objects. 

# SaveAndLoad Script
**NOTE: This is more of an explanation of what the functions in this script do. In order to see how to actually save a room and load it, go to the 'Saving an Object' and 'Loading an Object' sections below.**
The SaveAndLoad autoload script (save_load.gd) is used for both game saving (not important to us at the time) as well as room saving. It includes 3 functions for room saving. The functions are:

**room_save(room_id):**

This function takes in an ID as a parameter which is used to make a unique save file. It first checks if a directory called **temp** exists, creating it if it doesn't, and then makes an array of SavedData before calling **on_save_game** on every object that will be saved. The functionality of this will be explained in the **Saving an Object** section below. Once it has collected saves from every specified object into the **saved_data** array, it attaches the unique ID and uses the built-in Godot ResourceSaver to create a .tres in the temp folder.

In order to find this folder and the files, you have to go to the AppData and go to the project in Roaming. (I realize it is probably different for Mac and I'm not sure how to get there on it, unfortunately).

![SaveLocation](https://github.com/user-attachments/assets/fe77f306-ec85-41f9-9e2c-ad6fac38e8ce)

**room_load(room_id):**

This function takes in an ID as well. It then checks to see if a file exists with the given unique ID, if not it calls return. If it does exist, it loads the saved data from the file into a new variable before calling **on_before_load_game** on every object. This function is the same for every object. It simply removes itself as a child of its parent scene and then queue frees in order to prevent problems with duplicates. Once that has been done, it takes each object and loads its scene as a PackedScene before instantiating it and adding it to Main. From there, it checks to see if the object has an **on_load_game** and calls that if it does. The functionality of the 'on load' will be explained below in **Loading an Object.**  

**delete_room_saves():**

**NOTE: This function doesn't need to be used anywhere else besides the location it is being called now, main.gd.** The final function is used to delete all of the temporarily saved files. It checks to see if the 'temp' folder exists, opening it if so. It then goes through and deletes every file inside of the temp folder before deleting the folder itself. We cannot use the built-in DirAccess to delete folders that hold files within them which is why we need to delete all of the save files before deleting the folder. If there are any questions on this function let me know, since it isn't necessary I didn't put too much explanation into it.

# Saving an Object
In order to save an object, there are two steps you must take. First, you need to create an 'on_save_game' function in the object. This function will create a new instance of SavedData and assign any of the variables that you want to save to the variables in the SavedData class. Although I already stated it above in the 'SavedData' section, I will note that the scene_path and the position **must** be saved for future loading of the object. Outside of that, you can include or exclude any variables that you want! 

![SaveFunction](https://github.com/user-attachments/assets/61490b51-d6f4-4cb5-9639-c69bc0df5ca6)

The second step is to add the object to the saved_data group. This allows the save and load functions in SaveAndLoad to call the functions that are being created within an object by searching for nodes in the scene with that group. This step is important as none of the save or load functions will be called if this group isn't given to the object.

![SaveGroup](https://github.com/user-attachments/assets/2d3ef908-770b-4d91-a410-9f13b8745b63)

# Loading an Object
Loading an object has two parts as well. The first is dealing with what happens **before** the object is loaded. This occurs in the 'on_before_load_game' function. This function shouldn't really need to change at all for each object. It essentially just removes the child (the object) from its parent and then queue frees it to prevent duplication with the next step. 

![BeforeLoadFunction](https://github.com/user-attachments/assets/6726dd46-cae7-42c8-a1da-1578cde5adff)

The second part occurs in the 'on_load_game' function. This function is where you can set your local object variables back to what they were when the save occurred. The position global_posistion **must** be updated from the position saved, but other than that, all of the other variables are up to you! 

![LoadFunction](https://github.com/user-attachments/assets/d11abb0a-214e-4ecd-939d-6d671583a242)

# Conclusion
That should be everything that you need to add saving and loading to whatever object you are making! However, I also realize that I have been working on this for a while and understand it well which may mean some of the information provided is confusing or not clear. If that is the case, feel free to reach out and ask me to clarify, explain something, or just help get it set up! 

