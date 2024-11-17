# Overview
This page deals with using & managing the level transition system I added in [this PR](https://github.com/PennyS8/Diverge/pull/20).

# Main Scene
The `main.tscn` scene effectively acts as a container for the rest of our currently running game. It contains the Player, GUI and any other additional items we want the data for stored in-between levels. "Main" will effectively persist the entire time the game is loaded, outside of any main menus. This makes it suitable for things like our Inventory, Player object, any GUI elements, and more, but I can't think of any more right now.

![image](https://github.com/user-attachments/assets/2cc744e1-109b-4905-837e-cfb756964c0c)

At the time of writing, the main scene does not have a script associated with it.

# LevelManager
LevelManager is an **autoload** scene (file name `level_manager.tscn`) that acts as a container for our levels themselves. Its script contains logic for transitioning to new scenes. The current active level is a child of this Autoload scene.

## Functions
The only function you need to worry about calling is `LevelManager.change_level(scene_path, entrance_name)`. `scene_path` refers to the path of the scene in the resource directory. For example, `"res://modules/levels/debug/testing_grounds.tscn"`. `entrance_name` is a variable used to designate where the player is going to be positioned post-transition to the new level, and we'll get to that in a second.

Most of the time, you won't be needing to call these directly. Instead, you can handle this logic with mine and Max's already prebuilt `transition_zone.tscn`, or **TransitionZone**.

# Entrances
Loading levels this way presents an interesting problem. What if our level we're entering has multiple doors? How do we designate that we want our player to come out of door 1 and not door 2?

I present: Entrances. If you take a look at `placeholder_home.tscn` and `testing_grounds.tscn`, you might notice a child node of them called "Entrances". As a child of this node, I have one or more `Marker2D`s. These are an "Editor helper" node, meaning they don't actually show in the game world. They act as a marker of a specific in-world position with the following appearance in the editor.

![image](https://github.com/user-attachments/assets/8c7348ca-b55c-4606-b29a-3f41976a44b6)

This simply acts as a quality of life thing so that we can see where each of our entrance points are.

These nodes each have the group "level_entrance" assigned to them, and have a custom `name`. This `name` is what we reference in `LevelManager.change_level` in order to put the player at a position. When we load a new level, our LevelManager assigns a dictionary of every node in the "level_entrance" group, with their global positions as the value, and `name` as the key. So when we say player.global_position = entrances[entrance_name], it sets the player's global position to the corresponding entrance name's position.

# TransitionZones
This is where the magic happens! This is the main node you'll really need to use, aside from Entrances. Here's how you use them.

## Usage Instructions
1. Put TransitionZone in the location you want it in the world:

![image](https://github.com/user-attachments/assets/2990d7b5-6ae5-4c94-9acf-a3c970381924)

2. In the Inspector, set "Next Level Path" to the level you want to navigate to:

![image](https://github.com/user-attachments/assets/9134ecd1-f981-41ca-8a72-bb3e5a782422)

3. In the Inspector, set "Entrance Name" to the name of the entrance node you want your player to come out at on the other end. This should be a node inside "Next Level Path"'s associated scene. The entrance node can be any Node2D type, but make sure the it has the "level_entrance" group. **This will default to (0,0) if an entrance name is not input, or the entrance name is not recognized!**

![image](https://github.com/user-attachments/assets/7e8e4fd3-bff0-4cf4-80f8-6e6263982263)

![image](https://github.com/user-attachments/assets/664744cb-754a-436c-9efd-29edfde7a973)

### Voila!

You should be good now. When the player walks into it, it should transition you to the new level at the specified Entrance point!