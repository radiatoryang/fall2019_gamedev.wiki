**Week 1: The Door Problem** :
     The best job seems to be the environment artist. Environment artists have the job of forming the actual world of the game, bringing it to life and fleshing it out with details taken from the story, characters, etc. to do environmental storytelling. The worst/most boring sounding job to me seems to be the CEO with its extremely lackluster and un-involved job description. Perhaps the revenue coming from the project is nice, but it seems so much more satisfying to have a more direct part in it. However, something like the Creative Director, while also in a head position, sounds much more appealing as they oversee the entire process and get/give direct feedback from everybody else.

**Week 2: "3D Graphics: Crash Course CS #27"** :
* Why do we rely on triangles instead of quads (squares) in 3D graphics?
     Triangles are the simplest shape that can create a plane in a 3D space. A quad has one extra vertex.
* What’s the difference between Painter’s Algorithm vs Z-Buffer?
     Painter's Algorithm is ordering objects from farthest to nearest first and then rendering the whole object in that order. Z-Buffering doesn't need to order anything as it keeps track of the closest value for a pixel. Thus it only ever "paints" the closest picture for that pixel instead of the whole thing and having to overlap some parts.
* What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?
     The surface normal for the floor would be (0,1,0). The surface normal of my face would be (0,0,1).
* Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"* 
     Something I thought made a lot of sense was how 3D objects are shaded using surface normals to see how far from a light source the area is. While it doesn't look smooth in low-poly, I thought it still looked really cool in that style.

> **ROBERT:** if you want to learn more about 3D lighting, see https://learnopengl.com/PBR/Lighting ... the basis of the surface normal lighting equation is "n dot l" (dot = dot product) 

**Week 3:**
* I thought it was maybe because the program would store the render for later use so that it didnt have to recalculate the lighting and the object. Maybe Maya stores information from each render and it takes up space? Or maybe it's just not practical to keep rendering as machines run a fair bit quicker nowadays (so there's no need). [Correction: There was only wireframes in the main screen view!!]
* Some similarities between Maya and 3D Studio R4 is that both have 4 views for the user to switch between, both have a rendering tool to emulate an object in a scene, both have the basic move tool and vertex edit tools, and both have material assignment. 
* 3D Studio R4 was released in 1995. Some 3D games released in 1995 are Twisted Metal, a racing combat game, and Battle Arena Toshinden, a weapons fighting game. [Oops, I accidentally looked up the CD version. Some games from 1994 are Tekken and System Shock. Donkey Kong is not 3D (they rendered into 2D sprites!)]
* Fusion 360 is another 3D modeling program. It seems like it's used most to make printable objects and parts for use in the real world. 

**Week 4 : "how to do a gamejam" by Michael Brough** :

* Which of Michael Brough's steps seem most important to you? Why?
     I think #3 and #4 go hand in hand in being very important. Without the basics of the game, it's impossible to see it going anywhere and it'll feel exceptionally hard to continue. Also, having good controls gives the illusion of mechanic, so spending a bit of extra time on it wouldn't hurt. 

* So... what is your midterm game concept? (2-3 sentences maximum)
     I recently had a few face-to-face encounters with my fear of heights so I wanted to try and do a game about navigating some type of obstacle at a "high altitude." Parkour will most likely be the main gameplay. 

* What will happen in it? How big Will your game world be? Can you build all that?
     I'm not currently sure how to exaggerate the height aspect as being able to see outside into the Unity skybox sort of gives the impression of floating in space, but I wanted to make some assets to give the idea of being above a city or maybe some type of gap in land (a crevice?). If I do that though, it means I'll have to pull back on the detail and keep things pretty simple looking. 

* What will be hard to make? Foresee any difficulties? What do you need to learn to do?
     I think making a good immersion with assets and controls will probably be the hardest part (emphasizing the height). Also because I'll probably have to make a fair amount of assets, scoping the details might be a bit hard. I still need to learn to texture models in Maya, and most likely learn a but more about fine-tuning player movement. 