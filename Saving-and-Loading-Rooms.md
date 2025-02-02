# Overview
This page deals with setting up saving and loading for objects in dungeon rooms.

# SaveAndLoad Script
-Insert image here-
The SaveAndLoad autoload script (save_load.gd) is used for both game saving (not important to us at the time) as well as room saving. It includes 3 functions for room saving. The functions are:

**room_save:**

It has a *room_save* function which takes in an ID as a parameter which is used to make a unique save file. This function first checks if a directory called *temp* exists, creating it if it doesn't, and then makes an array of SavedData before calling *on_save_game* on every object that will be saved. The functionality of this will be explained in the *Saving A Room* section below. Once it has collected saves from every specified object into the *saved_data* array, it attaches the unique ID and uses the built-in Godot ResourceSaver to create a .tres in the temp folder.