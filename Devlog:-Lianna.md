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

**Week 5 : Midterm Devlog 2** : 
* What did you do last week?
    I worked on fine-tuning and adding mechanics to my game. I decided to add a more interesting block interaction to my game, blocks that drop after you touch them, as well as added a death camera movement for a "game over" scene that I will add text to later on. I fine-tuned the jumping more, testing out the different methods of detecting on ground and off ground states. 
* What are you going to do next?
   I still need to add one more block interaction, just moving blocks, and then work on building a better level. 
* What do you need help with? Are you going to code help desk or 3D art help desk?
   I might need help fine-tuning some of my code this upcoming week and I'm planning on going to code help desk.
* How do you feel about your progress so far?
   I feel good about it, there's only just some gameplay mechanics that I need to tuneup, and then I can move onto more level building.

**Week 6 : Midterm Devlog 3** : 
* What did you do last week?
      I worked on finalizing gameplay mechanics, such as block interactions between the player, as well as fine-tuning the movements and the physics of the player and the blocks. Also rewrote some of my code because there was a lot of redundancy and inefficiencies due to trying to working around bugs. I also had to fix some bugs involving the camera, which now has a sort of death "animation."
* What are you going to do next?
     I'm a bit behind due to being sick with a stomach bug and a cold, but I just need to build a better level and just a simple start and end scene. All the mechanics are done.
* Do you need any help with anything? did you go to code help desk or 3D help desk?
     I don't need help with too much, just need to catch up on my build.

**Week 7 : 10PRINT Chapter 10 "Introduction"** : 
* What is the difference between platform studies and critical code studies?
     Platform studies is the study of the platform itself that code is used on, not so much code itself, while critical code studies is the study of code and its structures, communications, etc. Both are in the same field, but they focus on different parts of the field.
* In the “RND(1)” in 10PRINT, What does the “1” do?
     The 1 tells RND to produce a psuedorandom number based on the current seed.
* What does the 10PRINT result resemble? How would you use it for a game?
     10PRINT resembles a maze. I can imagine using something like this to make procgen maze dungeon or something.

**Week 8 : 10PRINT Chapter 25 "REM Ports To Other Platforms"** : 
* Which of the ports do you like most? What does the book say about it?
     I like the Apple II port of 10PRINT the most. It's the one that looks the most similar to the original C64 one, both in code and in result. The book says this is like the sibling to the Commodore 64 because the processors are the same, so Apple II was like the easiest port to make.
* What is an "esolang"? What's the point of an esolang?
     An esolang is short for "esoteric (programming) language" and is basically a programming language that was created to "be unique, difficult to program in, or just plain weird" (according to the Esolang Wiki).
* In this list of esolangs, which is your favorite / which is most interesting to you? Why?
     There are so many here I'd like to look more into.... Two that jump out to me are JSFuck and Whitespace because it seems like a good way to just prank someone by hiding code, especially since JSFuck works anywhere that can read JavaScript.

**Week 9 : "What Do Prototypes Prototype?"** : 
* What type of prototype is example 2, and why?
     Example 2 is more of a look and feel prototype because it focuses on what the experience of using a certain function of the program would be like, rather than implementation or what that function is in context of the whole program. There is, however, just a tad of role prototyping because of the space-planning tests and the fact that there was a clear image of a chair. 
* What type of prototype is example 10, and why?
     Example 10 is also a look and feel prototype because it is entirely about how a user would use the prospective architect computer in their every day life, how its shape and weight, adjusted to emulate what the final product would be like, was interacted with along with other tools. 
* What kind of prototype are you making for the final project, and why?
     I am making an implementation prototype for the interaction between player and object with a bit of role prototyping. My prototype has the scripts needed to integrate it into the game, but within my scene, there is a small interaction to show how it might be used in game.


**Week 10: Devlog 10 (Final, Week 2)** : 
* How do you feel about the project?
     Because there aren't as many mechanics but rather rooms and words,  parts of cloning the game become really really tedious like wall placements and trigger placements. 
* What are you supposed to do for this week?
     For this week I was supposed to finish up building the Red Door vs Blue Door area. I finished putting up the walls for the three levels, and tested out one way we could put textures on the walls later on, just as a look and feel prototype. I also tweaked the scale of the player and  the environment a lot to get the perceived size accurate to the original. 
* What needs to happen next? What is most important to do?
     We need to start building the models used in the game. There are an intimidating amount in even just the endings we plan on building, as well as start getting more of the lines into the game. 


**Week 11: Devlog 11 (Final, Week 3)** : 
For this devlog, you can choose:
*OPTION A:* regular devlog entry... what tasks did you complete over this past week, what are you aiming to do next, and how do you feel about your progress / project?
*OPTION B:* code review prep... summarize what each of your C# scripts does, and how the different C# scripts interact during the game (do you have any manager scripts? which scripts activate other scripts?)
     I worked worked on two scripts for our clone, an interaction script and a receiver script. The interaction script is placed on the player while the receiver script is placed on any object the player will interact with. How it works is that the receiver script is a template that allows for custom code for whatever object it's placed on. The script has an IsActivated boolean that is switched on by the interaction script, aka when the player hits the 'use' button on an interactable object (an object that has a receiver script). Since the player only interacts with the environment directly by using things in the mod, this would be an easy way to implement the interaction for objects that each activate differently.

**Week 12: Devlog 12 (Final, Week 4)** : 
* What tasks did you complete over this past week?
     I started creating some of the textures for the game as well as tried to find a plausible way to organically create ones similar enough to the game. I think I will have to find some real life bases for some of them and edit them. I also started using ProBuilder to replace the walls for our map in the Red vs Blue area since we've decided that that'll be the easiest to put textures on rather than individually making textures for each wall.  
* What are you aiming to do next?
     I plan on finishing placing all the walls in this area and perhaps helping out in another. I will also continue making the rest of the textures and then help with some of the models. 
* How do you feel about the project?
     I'm a little surprised at how much actually goes into even just cloning a game, and not even a super complex one. There's a lot of details that you have to think about early on so you're not caught with figuring out how to implement them with your stuff later on. 
* Did anything surprise you in the past week?
     Yes, I thought ProBuilder would be easier to use but there's little things that clash with Unity's own functions that I keep having to work around because I forget they're a thing. 😔 

**Week 13: Devlog 13 (Final, Week 5)** : 
* What tasks did you complete over this past week?
     Finished replacing the walls of the Red vs Blue scene, but still need to figure out the ceiling and floor. Also did the basic button model for the elevator. Also sourced some more materials I can edit into textures to use for the game, but now it might just end up being simple colors for timing purposes.
* What are you aiming to do next? Why?
     It's model and texture crunch time, boyz. The code and implementation is all done. Not sure how to fix the sticky walls thing, so we might just have to leave that in. But the first thing I'm doing next is the full elevator model.
* How do you feel about progress on the project? Has it been slow or fast? Why or why not?
     I feel like it's been going slow on my end. Haven't been able to get as much done as I would like due to other obligations and trying to complete projects/assignments due earlier than this. So we're a little behind now. We just gotta start getting the models and textures done to fill out the presentation side of things.


**Week 14: Devlog 14 (Final, Week 6)** : 
* What are you aiming to do next?
     We're gonna be working only on the models and textures at this point. All the gameplay is done, and we only have to work on presentation as well as the final merge into one. 
* We are nearing the end... does the project feel finished? Do you see the finish line in sight? Why or why not?
     The project is definitely not finished. The blocking is pretty much done but there's a lot of other stuff to fill in in terms of looks. The finish line is a bit farther than I would like it to be, but I think it's in sight. We started out strong but things slowed down, especially now that we've all been bogged down with finals and other projects. 
* If you had to redo this project, what is one thing you would've done differently?
     I think I would've liked to try to redo the original game rather than the mod. It would be even harder but a change in scenery seems nice at this point. But if I had to do the mod again, I would've perhaps shifted the focus to models earlier for at least one of us. There was an unprecedented amount of models to be included, and I underestimated how hard it is to do nice textures. 