
A typical level or dungeon room will have a node hierarchy such as imaged below:

![image](https://github.com/user-attachments/assets/598408d3-911e-4967-b47c-55b38e56a6d1)

Notice that all of the tile map layers are a child of a common node. We want to change the type of the parent node here to a NavigationRegion2D.

Now we set the Navigation layers of the NavigationRegion2D to be layers: 1 & 2.
Now selecting the Floor's tile map layer we open up the "Tile Set" resource and click "Add Element" under the "Navigation Layers" tab.

![image](https://github.com/user-attachments/assets/5dd472fa-a725-4d5c-bdef-5604eeb23b86)

ONLY select layer 2 under the Floor tile map layer's Tile Set resource. The layer 1 we gave the navigation region will come in next.

Now we can set up the NavMesh with the Tile Set. In the "TileSet" menu, in the "Paint" tab we want to "Select a property editor" and find "Navigation Layer 0" (Don't worry about the 'layer 0' not matching the nav-layers 1 & 2 that we have been using, idk why it says 'Layer 0').

Now select the tile set that we've used for the floor tiles of the room/level.

![image](https://github.com/user-attachments/assets/a5821835-f3c1-4754-b237-3c96bbd3388e)

In the "painting:" section it may already have a blue bounding box that takes up the whole example tile. If not, do so now. Now we want to select the floor tiles in the tile set that we want the enemy to be able to walk on.

![image](https://github.com/user-attachments/assets/594ba219-15db-4755-b94e-c5d0592c0049)

Now we go back to NavigationRegion2D node and in the "Inspector" window we want to give it a new Navigation Polygon.

![image](https://github.com/user-attachments/assets/655acec2-155d-4b83-b9aa-b1a09f72c58d)

Lastly we just need to click "BakeNavigationPolygon" (see image below).

![image](https://github.com/user-attachments/assets/a1e4b6c9-3cbe-4a39-a66b-31e9c9cb0fa2)

This should now show the debug polygons that define the region the enemy can walk on.

NOTE: This navigation may not be accounting for obstacles that may be in their way. Additional steps are needed to define objects that the enemy must avoid.