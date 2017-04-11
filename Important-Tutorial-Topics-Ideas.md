Some Basic Concepts: 
* Taking input like text from text box or a button press (we've only done key press so far).
* Changing scenes (this could likely be a part of another tutorial).
* Moving Characters with key press.
* Hovering over an object and having it move.

More Advanced Concepts:
* Prefab objects?? (walls?)
* Data Structure scripts. Simple.
* Noise/Sounds.
* Serialization of Data.

Marli's Tutorial Notes::
Existing tutorials:
1. 01 Color Capture: scene, game object, component, MonoBehavior, Script, Debug, Color, moving between IDEs and scripting
2. 02 Phun with Physics: physics, scene, game object, component, MonoBehavior, Script
3. ??? Not on the git repo yet.

Note that for both of these tutorials that it is necessary to add the sprites (and scripts if it applied) to the game objects. For 1, the images need to be turned into sprites then added as textures. 

Also note that in 2, ball starts as a dynamic object even though the instructions later say to switch it to a dynamic object. The collider is already a sphere despite initial instructions to make it one.
The ball is already limited to the X domain (the Y direction is frozen), this may mean that the ground component is useless.