# Week 14 - Final Project Milestone 6

_1. What are you aiming to do next?_

Wrap up audio design. Polish up UI and model a new player character (our player ship was a highly functional prototype, but it wasn’t an actual Maya model, so it’s time to turn it into one!). Make the new SkyBox (again, our previous SkyBox was a highly functional prototype, but time to make a real one!)

_2. We are nearing the end… Does the project feel finished? Do you see the finish line in sight? Why or why not?_

This project doesn’t feel finished, partially because we wanted to do the boss, but we cut it. But in terms of removing the boss fight, the project feels close to finished, but it’s disappointing that we had to scope down. At this point, a lot of the changes to be made feel more “cosmetic”--replacing things that already work in their jobs with something better. 

_3. If you had to redo this project, what is one thing you would've done differently?_

Ah, jeez, use a state machine for the shooting instead of writing the pure spaghetti code that I did. Probably also started working on the audio earlier as well. It was frustrating this past weekend trying to figure out how to make some of the sounds that come up in Star Fox (like lasers, and weird, specific


# Week 13 - Final Project Milestone 5

_1. What tasks did you complete over this past week?_

I modelled an enemy mech, fixed a few bugs in one of my scripts and greatly simplified the charged laser logic. I also began working on the menu system (starting the game, pause, etc…)

_2. What are you aiming to do next? Why?_

Modelling more objects, sound design (because our game is silent right now!), more work on menu systems. A lot of my remaining work, I think, will have to do with visual and audio aspects, not so much coding. If time permits, though, I’d still like to use a state machine to implement the shooting, because that will make it cleaner, less buggy, etc… 

_3. How do you feel about progress on the project? Has it been slow or fast? Why or why not?_

We sprinted at the beginning, then dipped for a few weeks because everyone had exams and projects, but I think we’ve picked it up again this past week. Personally, though, it feels a little slow, because I’m not the best at coding, and since I’m dealing with the shoot system, it takes me a long time to produce a little code and even longer to debug. 

# Week 12 - Final Project Milestone 4
_1. What tasks did you complete over this past week?_

Worked on modelling some of the powerups (bomb replenish pickup, upgrade laser, silver ring, gold ring). I also refactored some elements of PlayerShoot.cs (using enums) and tried to use a state machine for it as well (to make locked-on charging less buggy and take fewer lines of code), but turns out that will take a lot of time and work and isn’t the best use of energy at this moment. 

_2. What are you aiming to do next?_

More modelling (I’m going to be working on some enemy models). 
Over the Thanksgiving break, I’d like to start taking a crack at implementing shooting using a state machine, but again, only if time permits. 
Refactoring some elements or the shoot script as is (implementing target found) and adding conditions for targeted shot (lose it if the enemy goes off screen, gets destroyed before releasing, etc…) 

_3. How do you feel about the project?_

It went really well in the first couple of weeks, but it’s starting to slow down a little bit. We’re going into the final chunk of the semester and people are starting to have less and less time. But I still feel like we’re where we should be (since we dashed in the beginning, slowing down the last couple of weeks was okay).

_4. Did anything surprise you in the past week?_

How difficult it would be to implement the state machine for shooting! It's not that I thought it would be easy, but when I showed it to a friend for help, he said it would take a rather long time, more than I might have. Conceptually, it’s easy, but it’s going to take a lot of work to actually implement. However, other than refactoring code, I was a little at a loss for what I should be doing. It feels like we’ve done the most "fundamental" parts of the clone (player controller, enemies, etc… basically things that involve code) and we're starting to move into the more “surface” components (modelling, texturing, etc…). In terms of code, the biggest thing left is scripting the level.


# Week 11 - Final Project Milestone 3
Code Review Prep 

_1. PlayerShoot.cs_
The most heavy-duty script that I am responsible for. This script handles all forms of attacking the player can do: shooting various types of lasers, charging up blasts (and targeting enemies with charged blasts) and launching bombs. As the script that handles shooting, it instantiates prefabs that have the BlastMovement.cs script on them. PlayerScript.cs also enables the detection collider (which in turn also enables/disables LockOnManager.cs) for getting a targeted enemy when the laser is charged up. This script is quite complex as it handles hitting laser powerup objects to change the laser type. This is important because enemies rely on each laser’s tag/each individual blast knowing what type of laser it is to properly take damage. 

_2. BlastMovement.cs_
A script attached to every type of blast the player can instantiate. It is responsible for the properties of each blast that the player can release. Properties include the target (if it was a targeted laser then it will just move toward the scope node, if it had a target, it will chase the target until it destroys it), the amount of damage it does, its movement speed and how long it was fly through space before it gets destroyed if it doesn’t hit something first. Although this script does not deal damage itself, it lets enemies know how much damage they must take when they are hit directly by a blast/within the radius of a bomb.

_3. LockOnManager.cs_
A helper script that is on a GameObject that is only turned on when the player has charged up a laser and has the capability of targeting an enemy object. Its status (as enabled or disabled) is managed by PlayerShoot.cs. When it is on, PlayerShoot.cs will continuously check LockOnManager.cs to see if it returns an object to target. 

_4. LevelManager.cs_
Currently is the most basic “press [R] to restart”, but will eventually be responsible for handling start conditions, in-game menus, etc…


# Week 10 - Final Project Milestone 2

_1. How do you feel about the project?_

Feeling pretty good about it! We’ve made it a lot further than I thought we would have by now, which is good! The fundamental player character controls and actions are complete (flying around, shooting). The fundamentals of the scene itself are done as well (moving forward, enemies coming toward player). Also, the team has been working well together (no conflicts of interest or how to implement something, good communication when someone makes changes to someone else’s scripts or assets, etc…). 

_2. What are you supposed to do for this week?_
This past week I was responsible for fixing shooting scripts. This week the goal is to try and make shooting more general so it can be used by both player and enemy alike (the only difference would be enemy shoots automatically and player shoots with input). 

_3. What needs to happen next? what is most important to do?_
In terms of overall project, the player health UI element is being implemented this week. In terms of my own role, it’s time to model some assets (like the bomb) and possibly work on the AI for Team Star Fox characters, and possibly help with UI, but tasks for this week haven’t been divided completely yet. 


# Week 9 - "What do Prototypes Prototype?"
_1. What type of prototype is example 2, and why?_

Example 2 is a “Look-and-Feel” prototype for a 3D space-planning application. The goal of this prototype was to get feedback from users as quickly as possible to see if using the application felt good. 

_2. What type of prototype is example 10, and why?_

Example 10, the “Pizza-box” prototype, is another look and feel prototype. Designers had an architect carry around a pizza box as a stand in for a laptop to observe how the carrier managed the weight and size. 

_3. What kind of prototype are you making for the final project, and why?_

Since the main goal of this project is to clone the systems of a game, my group’s Star Fox 64 clone is primarily an implementation prototype--a prototype concerned with techniques and components used to actually make a product function. 

# Week 8 - 10PRINT Chapter 25
_1. Which of the ports do you like the most? What does the book say about it?_

The Unicode Perl port of 10PRINT because it looks most like a complete maze. It’s also the port in which the lines look the smoothest. The use of Unicode characters is what gives the output its less pixelated, connected appearance. 

_2. What is an “esolang”? What’s the point of an esolang?_
An esolang--eso standing for “esoteric”--describes a programming language that was designed for experimentation, or a joke, rather than practical programming.

_3. In this list of esolangs, which is your favorite/which is most interesting to you? Why?_

Piet seems the most interesting because I like languages that have a more graphical output. Also, the output looks like modern art (literally looks like something straight out of MOMA), which makes me think about the “definition” of art. If a computer can replicate it perfectly, does it count as art? Is art and freedom of expression one of the things that’s being taken over by automation? 


# Week 7 - 10PRINT Introduction
_1. What is the difference between platform studies and critical code studies?_

Platform studies focuses on the hardware and operating system on which the code runs. Critical code studies analyses code in a more holistic way--it takes platform studies into account, but also considers authorship, design process, function, coding conventions, language, etc… 

_2. What is the “RND(1)” in 10PRINT? What does the “1” do?_

It returns a “random” number between 0 and 1. The number, whilst hard to predict, is not truly random because it always still follows the same sequence--if RND is called consistently at the same moment (ex, at startup), it will always produce the same number. 
The 1 is the seed with which RND will produce a number. 

_3. What does the 10PRINT result resemble? How would you use it for a game?_

10PRINT will generate something and continue to run until it is interrupted. Perhaps this could be used for generating maps, environments, textures, etc…? 


# Week 6 - Midterm Project Milestone 3
I continued to work on the interaction between objects and tweaked the character movement. Added a lot of objects into the scene (both items that can be picked up and win items) now that the interactions are working a little better. Also added a (rather ugly, but functional) main menu. Changed the collection of bananas to entering a trigger zone rather than pressing a button like with all other objects (previous biggest bug). Most importantly, finished the win condition (collect all of the bananas in the scene and all controls will freeze themselves except for pressing 1 to restart). 
This week I plan to create a new player model and a few more objects in Maya. I also plan to rework the actions that can be taken after collecting all of the bananas (such as adding buttons rather than just always pressing 1 to restart). There is one small bug that I have yet to tackle (that I will probably go to code help desk on Tuesday for)--the text saying “press ‘x’ to stack” is only appearing for the first instance of trying to stack one particular object. For subsequent times picking up that same object and approaching another one, the “stack” feature still works, but the text doesn’t show itself. 


# Week 5 - Midterm Project Milestone 2 

I reorganised a lot of the code (putting the pick-up on the player instead of the box itself, changed the pick-up check to use raycasts rather than just checking for things in a range). Added a jump mechanic in order to actually be able to on top of the objects (I spent some time reading about implementing climbing and after bumbling around for a couple of hours, decided climbing was too complicated and not worth the amount of time being put into it (at least for this specific project)). I also added some small, but important, features, such as “press r to restart” and fixed some of the text elements so they spawn in the correct places and at the correct time. 
I’m trying to think of a good way to stack items on top of one another, but haven’t gotten so far. I’m feeling “one stroke above par” for my project--all of my classes are out to get me for the first 2 weeks of October so I haven’t been able to put as much time as I would have liked into the project so far, but I feel confident that I can catch up still. 


# Week 4 - "How to do a Game Jam" 

_1. Which of Michael Brough's steps seem most important to you? Why?_

Step 2. It’s all about believing what you’re doing will work. Trusting the idea is the hardest part, everything else after that is just the nitty gritty (physical) stuff. And, in contrast, step 9 also carries some weight. Although it’s never good to give up and lose faith in your idea (which is what it seems to be in the context of his list), there is also a point in which you just might have to stop pursuing a certain idea if it isn’t working… And that’s okay! 
Step 10. Maybe not the most important step, but just something important to me personally. Step 10 reminded me of Miyamoto’s quote, “A delayed game is eventually good. But a rushed game is forever bad.”

_2. So... what is your midterm game concept? (2-3 sentences maximum)_

I’m a very short person--just this morning I couldn’t reach the toilet paper in the cabinet above the fridge. So… “Elf Trying to Reach the Shelf” (working title) will be a (physics) game in which players stack items to be able to reach high-up places.

_3. What will happen in it? how big will your game world be? can you build all that?_

You can walk around, pick up items, and stack them! (and maybe, if time permits, do the physical action of climbing up the objects to reach whatever object is out of reach).
I certainly hope I can build all of it. 

_4. What will be hard to make? foresee any difficulties? what do you need to learn to do?_

The climbing feature and fine-tuning the physics might be tough. Also figuring out how to implement stacking items visually will take some thought (throwing the object up? Or when you’re near the stack just simple ‘press __ to stack’?) 
Presently, I’ve gotten the ability to pick up objects to work, but I’m struggling with trying to make it so the player can only carry one object at a time--it might take some script reorganisation to get it to work properly. 


# Week 3 - "Messing Around in 3D Studio R4"

_1. Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?_ 
Perhaps because it would take a very long time?
Maya already does part of it for us? 

_2. Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities. (bonus: in Maya, the Lathe tool is called "Revolve"... here's a tutorial on how to use it: https://www.youtube.com/watch?v=JYTCtUn_WGc)_ 
1. Free-hand drawing. Drawing lines. 
2. Move Vertex.
3. (Implemented a little differently, but setting the material of the object. The user was manipulating the light on the object). 

_3. What year is 3DS 4 from? Google / name two 3D games from that year._ 
1994. 
Donkey Kong Country. Tekken. 

_4. Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?_ 
Cinema 4D Studio. It’s used by graphics artists, architects, designers and 3D animators and widely used in the film industry.
I would be interested in learning Cinema 4D Studio--I watched a 8-minute tutorial clip of basic functions and it looks (relatively) straightforward. The interface also seems very user-friendly (there aren’t too many buttons, and the buttons are big with clear images, rotating around the object/scene is simple, etc…). It looks like a very powerful tool, though, which is a little bit daunting and exciting at the same time. 


# Week 2 - "3D Graphics - Crash Course Computer Science #27"

_1. Why do we rely on triangles instead of quads (squares) in 3D graphics?_
Simplicity. Three points in space can clearly define a single plane. Squares and other shapes with more sides have multiple possible planes. 

_2. What’s the difference between Painter’s Algorithm vs Z-Buffer?_
The Painter’s Algorithm: organises and render all polygons in a scene from farthest to nearest. Alternatively, Z-Buffering is faster and keeps track of the closest distance to a polygon for every pixel on the screen. It works similarly to Scanline rendering but instead of filling in the pixels, it records the distance of the polygon with the Z-buffer distance. Furthermore, it also tests to see if a specific pixel would even be visible in the scene. 

_3. What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?_
The surface normal of the floor is the perpendicular axis: the y-axis. In Vector3 notation that would be (0, 1, 0). The surface normal of a face is the perpendicular axis. 

_4. Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"_
I didn't know there was such thing as a "Painter's Algorithm". And I'm curious about how Z-Buffering works when it comes to the "pixels that don't appear in a scene". What if the camera shifts around and a pixel that previously wasn't seen comes into view somehow? How does the algorithm deal with that? 

**(ROBERT: the game engine synchronizes z-buffer refresh rate + your display refresh rate... when these are out of sync, you actually get screen tearing, which is what "VSync" solves... see https://www.digitaltrends.com/computing/what-is-vsync/ .... this isn't a GPU problem necessarily, it's an architectural problem of how graphics work)**


# Week 1 - "The Door Problem"
1. Which industry role(s) sound the best and/or worst to you? 
They all sound a little bad and good in many ways. 
The Creative Director simultaneously sounds like the worst and best role because it involves making decisions which will impact everyone in every department but also might be a little bit easier because as things change over time, artists, programmers, etc… will have to constantly be going back and changing their hard work. For example, if the art director part way through decided that they wanted another style of door, that creates a whole extra set of work for the environment artist and animator. 

2. Which role(s) was surprising, boring, easy, hard, cheap, expensive, or…? 
Monetisation Designer was not as much surprising, but sad to admit that it’s needed. Everything feeds back to the money machine.  
I used to see QA as an easy role, but after some time testing my own games and other peoples, I’ve come to realise that it’s not too easy thinking about all of the things that could potentially break the game. I certainly wouldn’t think to throw a grenade at the door if this article hadn’t listed it. 
