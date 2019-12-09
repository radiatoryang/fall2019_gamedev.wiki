Last week, oh geez. <br> 

I worked mainly on more texturing this week, and I went to look at the health manager script yesterday but I'm a bit confused about which I should be using, so I'm trying to figure out how to get everything into just one of them instead of having two confusingly in the Enemy Scripts folder. I'm working on modeling one final enemy type and then I'll be texturing that and it should be done by tomorrow night. For the texturing I just uploaded them as .png files into their own folder in Assets, so that George could slap them onto their corresponding things. If they don't look exactly right or even good I'll just fix things up, no problem.  

***

Another week closer to the final due date...<br> 

I didn't get to work on much over the break due to some personal stuff. But! I got some texturing started and mainly focused on that when I had time to work. I spent a lot of time looking more into coroutines for figuring out how to space the turret's bullets, but realized I could do the same thing with an InvokeRepeating which is less of a headache for me. I'm going to start modeling the butterfly enemy and the turret, and then people are sending me UV maps to texture. 

***

Week 12 <br> 

This week I fixed up my code to make it look better and took out unnecessary variables. I also created a turret enemy to attach to enemies. This is supposed to just attach onto the enemies and shoot at the player. I have the turret aiming for the player by using LookAt(), but right now it's just firing a bullet every frame so I need to work on doing a coroutine which I'm not super familiar with, so I'll need to play around with it for a little bit and will probably end up asking for help on it if I somehow still don't understand or if it's not working for some reason. This week I'm gonna focus on cleaning up the scripts to make them more efficient as well as adding the red/white screen flashes and explosions when enemies lose all their health. 

***

Week 11? <br>

My code is all on the behaviors of the enemies in our game, so I've been focusing on making sure the enemies fly the way their supposed to and tuning numbers. It's weirdly broke last night right after it worked when I showed my friends, so I went in and changed a few things around. I have a ton of comments in my code, and some of them are just notes to myself or notes to the group as a whole, just some questions whenever I run into something that confuses me. <br> <br> 
There are a few scripts that manage how the bullets work that were placeholders, so I'm figuring out how to do that and put them with my enemy behaviour script efficiently so the game doesn't run any slower. 
***
**Yet another week...** <br>
* how do you feel about the project?<br>
I think we're making really good progress on our game. As of right now we can have the player fly around well and have them hit asteroids. There's a basic health element, and we're working on integrating enemies into the code now. 
* what are you supposed to do for this week?<br>
for this week, I need to finish up the basic enemy movements, because the ones that make trails are giving me a hard time. At first I tried to just use a trail renderer but realized that there can't be colliders on a trail renderer without giving me a headache if at all, so I'm re-working how I want to do this. It should work similar to how snake would work but I need to figure out how that would work in a 3D space and to make the ai move in a specific pattern. 
* what needs to happen next? what is most important to do?<br>
It's most important to make sure we have enemies firing at the player more than even the trail-making enemies, they work now but we need to make it so that bullets are destroyed after entering the trigger and causing damage to either the player or the enemy. I think figuring that out and the health system and how it works with the companion ai is more important than really focusing on art right now. 

***

Another Week Later: 

* what type of prototype is example 2, and why?<br>
The prototype is a look-and-feel prototype, which is supposed to just give the general "look and feel" of the box thing they were showing in the user interface. It's interactive, but it's not actually functioning how it would function as a finished project, it's just focusing on the artistic aspects of it more than the code itself. 
* what type of prototype is example 10, and why?<br>
It was basically a look-and-feel prototype, but it mainly focused on the "feel" aspect. They weighed the inside of a pizza box to what they believed the general weight of the laptop would be, allowing them to figure out that the "laptop" would feel too clunky if it was so rigid. It's how they got the idea of rounded corners be "feel" softer than the pizza box. 
* what kind of prototype are you making for the final project, and why?<br>
We're doing an implementation prototype and a look-and-feel combined, Bec cause we need ours to feel like the game and we're implementing our best ways to mimic the systems within the game. 

***
Week IDK: 
* Which of the ports do you like most? What does the book say about it?
I think the Unicode Perl looks the best with the 10PRINT, just because there's no gaps and look the most together out of all the ports they list. The book says that Perl uses two different characters to create the overlap between characters so there's no gaps like the other ports have when doing 10PRINT. 
* What is an "esolang"? What's the point of an esolang?
An esolang is short for an esoteric programming language. They are how a program is written, they can mainly be used to communicate something to a program efficiently and minimalistic. There's a lot of different reasons for why an esolang is structured a certain way, but overall they are how the program needs to be written.  
* In this list of esolangs, which is your favorite / which is most interesting to you? Why?
LOLCODE looks so weird and hilarious, but also ArnoldC is super cool looking too. I feel like they would be relatively easy to remember just because of how absurd they are, while still being simple enough to understand how to use them. 

***

IDK What Week We're On Anymore: <br> 

* What is the difference between platform studies and critical code studies?

Platform studies is what the program is running on, like whatever hardware it's on. Critical Code studies is more like the computer science philosophy. It goes over like the language the code is in, I think? I didn't fully understand. 

* RND(1), what does 1 mean? 
Not completely sure I understood what this meant, but I think it's a parameter? Is it binary, or can there be numbers between other than 0 or 1? 

* What can you use 10PRINT for? 
For anything where you need repeated numbers, I had it explained to me that it would probably work for something like procedural generation, but again, I don't really get how this would work from the reading alone. I would probably need to hear it explained in class or see how it would work to understand it. 

***

Week 4: <br>
* which of Michael Brough's steps seem most important to you? why? <br>
I think the step that says to start with the smallest thing and build from there, I get very caught up in the more complicated details and forget that I need to start with the basics before I can do anything else, and that it'll be much easier if I just start little by little. 
* so... what is your midterm game concept? (2-3 sentences maximum) <br>
My game concept is based on a house that went all out over Halloween when I was a little kid. The goal is to make it to the top of the driveway to get the King Sized Candy Bar.   
* what will happen in it? how big will your game world be? can you build all that? <br>
The game world will be confined to this one driveway, but I'm going to make it look a little larger to accentuate a kid's perspective. As the player goes up the driveway there will be "scary" halloween-monsters that pop up based on location, and you will gather more and more "bravery" as you go up, if the player has over 5 things of bravery they receive the candy bar, if not, they instantly run down the driveway back to their mom.  
* what will be hard to make? foresee any difficulties? what do you need to learn to do?<br>
figuring out the system for collecting items and setting all the different triggers are what I'm most worried about, specifically keeping all the triggers straight in my mind and organized.  

***


Week 3: </br>
* Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?<br>
To check lighting so they can see how the model is shaping, if it's correct or not. We don't need to do these renders now because that lighting element is built into the program.<br><br>

* Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.<br>
1. There's a smoothing element in 3DS like in Maya. <br>
2. There's a  tool to assign a "material" to an object. We haven't used it yet in class, but it's possible to add material or image overlays onto our objects in Maya too. 
3. The tools like Scale/Rotate/etc. are all in 3DS like how they are in Maya too, from what I could tell. 

bonus: in Maya, the Lathe tool is called "Revolve"... here's a tutorial on how to use it: https://www.youtube.com/watch?v=JYTCtUn_WGc <br><br>

* What year is 3DS 4 from? Google / name two 3D games from that year.<br>
1990s, 1996. Year of Tomb Raider and Quake. edit: I was wrong, it's 1994. Donkey Kong & Final Fantasy VI.<br><br>

* Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?<br>
I found one called "Houdini" which, when I googled it the first video talked about how Houdini is the best 3D modeling software available right now, I couldn't tell much from the video I was watching to see how it worked, but I looked similar enough to Maya. The guy doing the tutorial was copying from a lego blueprint to make a 3D version of a lego character, which I thought was a cool approach but I don't know if that's independent of Maya. 

***
Week 2: </br>

* Why do we rely on triangles instead of quads (squares) in 3D graphics?
<br>We rely on triangles instead of quads because it’s easier for programs to graph three points instead of 4+ or even 2. It creates a better structure for 3D models. <br><br>
* What’s the difference between Painter’s Algorithm vs Z-Buffer?
<br>Painter’s Algorithm looks at the distance of objects and orders them from background to foreground and then renders objects based on their distance. Admittedly, Z-buffering makes less sense to me, but from what I understood it layers objects without them needing to be sorted. However it uses floating decimals which can create a rounding problem which causes some objects to overlap and the program to not recognize which object goes in front.<br><br>
* What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?
<br>Honestly, I didn't understand Surface Normal all that much, I feel like she rushed through a definition of it. All I could gather from it was it was how the points of the object related to how they reacted to the lighting? Which doesn't seem right when I think about it now. After trying to read a few math articles I know it means reading the points as perpendicular to the surface. But I still don't really understand how to relate that to a floor or my face. <br><br>
* Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
<br>The Painters Algorithm sounded cool but the Z buffet was difficult for me to understand completely. Like I said earlier too, surface normal didn't make much sense to me either. I did think that it was interesting seeing how different types of shading work in these programs, and the visuals for how triangles worked with filling in shapes was a welcome visual for understanding what she was talking about. 

> **ROBERT:** images of a ZBuffer (aka depth buffer) might help you visualize how it works... white means closer, black means further (or the other way around) https://www.google.com/search?q=zbuffer&source=lnms&tbm=isch

***

Week 1: </br>

"The Door Problem" is definitely one of the easier ways to break down the different aspects of the gaming industry to people that don't know much about it. It's especially interesting when England goes further in her post to break down how the specific jobs would be functioning within the singular door problem, especially when she says the player wouldn't even notice the door. It's the level of detail that goes unnoticed in the process of creating games that I don't think many people understand. For all the thought to go into something as small as a door- even if sometimes it's not as big of a deal as she's making it- calls for a lot of different jobs and functions. 

Based off of her examples, being a writer, sound designer, or designer sound the most interesting to me. The boring ones, even though they're necessary for large games especially, are the more corporate roles. In larger companies it seems like they would all be very separate from each other, but I think in smaller companies where roles are blended it gets more interesting (and confusing for people that already don't understand how games are made). 