## 1. prototype the 3D world in the Unity editor
- add a big floor plane
- roughly place landmarks / obstacles / game objects
- (for now just use 3D cubes as placeholders for all this, just think about the space / organization)

## 2. prototype a capsule player controller
make a player object that we can control with WASD and/or Arrow Keys

you choose the complexity:

__OPTION A: if you don't need collision in your game,__ you can **reuse the simple CubeMove.cs controller we made in class**

you can also write a TopDownCamera.cs script, and put it on your Main Camera so that it will follow your player object (like in Diablo)

     // put this script on your Main Camera
     // and make sure your Main Camera is already pointed down
     declare a public variable of type Transform called "myPlayer"; // make sure to assign in Inspector

     UPDATE:
          // remember... to access the script's transform, write "transform" (with lowercase "t")
          move this transform to myPlayer's position;
          move this transform up 5 units on the Y axis;
          move this transform back 5 units on the Z axis;

__OPTION B: if you need collision detection,__ you will have to use [CharacterController](https://docs.unity3d.com/Manual/class-CharacterController.html) (specifically, [CharacterController.Move()](https://docs.unity3d.com/ScriptReference/CharacterController.Move.html) )... try translating the pseudo-code below into C#:

    // put this script on a capsule with a CharacterController component on it
    // also: make sure to parent the Main Camera to the capsule, behind it (third-person game) or above it? (top-down 2.5D game)

    // make sure you assign this reference in the inspector
    declare a public variable of type CharacterController called "cc"

    UPDATE:
	// TODO: make sure to multiply directions and values with speed values

	if player holds W, call cc.Move( transform.forward )
	if player holds S, call cc.Move( this transform's negative forward direction )
	if player holds A, rotate this transform to the left
	if player holds D, rotate this transform to the right

	// TODO: I wouldn't bother with jumping, but if you have to, look on the CharacterController.Move() Unity manual page for more on that

      // apply gravity
      call cc.Move( downwards )
## 3. write a hint script
make a hint system that measures the player distance or position, and offers appropriate on-screen text clues, for example:

     if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { 
             uiText.text = "go West until the palm tree!"; 
     } else if ( player.position.z < -30f ) { 
             uiText.text = "you went too far south!"; 
     }
write at least **four (4) different hints** that appear at different places in the world
## 4. write a treasure script
lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure

if you need to review how to use Text UI in Unity, [here's a video tutorial](https://www.youtube.com/watch?v=wlY5sRewfVQ) (or, you can parent a 3D Text Mesh to your camera, and that's kind of the same thing)

## 5. art pass your prototype
when you are done prototyping with cubes/spheres, do an "art pass" and spend 1-2 hours in Maya to model some assets
- Model a [“Basic Boat”](https://youtube.com/watch?v=4XknV_B9bno) in Maya (if you can make something better without a tutorial, then do that)
- Model at least 4 more objects in Maya: 3 landmarks and 1 treasure object (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself in Maya)
- NOTE: when you replace art assets in-game, just parent the Maya models to your prototype objects, and turn off the placeholder renderer... e.g. if you had a capsule character controller, then just parent your new Maya model onto the player object, then turn off the capsule's mesh renderer... **do NOT remake the entire object from scratch!**