01 Intro
Sep 9th/2019

If I'm supposed to answer by my personal romanticism, then I would say "Designer". It most closely resembles my (very arrogant and tunnel-visioned) dream of being an indie game developer.
I’ve always been working on my own or in small groups until now (mostly on my own). It was the vibe of participation and personal expression that drove me into this industry. I’m fine with being solely a branch worker instead of drawing the frame but being the one in control of what the game’s general direction is satisfying even considering the stakes.

I remember when I was taking Jesse’s Intermediate Game Design. He talked about what the game industry nowadays mostly need is actually the “Legal”, especially if you aren’t going to work in one of those leviathan companies. But who knows, usually its already likely to be too late to follow the trend when things are becoming a trend already.

------------------
03 Crash Course 3D Graphics Response
Sep 11th/2019

Why do we rely on triangles instead of quads (squares) in 3D graphics?

This is because of the fact that three dots are the exact minimum number we need to define a 2D surface. 

What’s the difference between Painter’s Algorithm vs Z-Buffer?

Painter's Algorithm would Render every single polygon's every single pixel from back to front. Z-buffering instead, would first sort every pixel, making sure that only the front-most surface's (towards the camera) pixel would be rendered. (which means overlapped pixels won't be rendered at all) Generally, Z-Buffer would save more processing power when occlusion happens.

What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?

It's the y-axis. Since my face isn't necessarily flat, there isn't a specific normal then. But if I have to give an estimation then I would say where my nose is pointing at.

Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

For real, I've only had rough and blur knowledge on how exactly the Graphics Card works and why do we need a separate processer only for image rendering. I've never thought that the computer has to (and is able to) do sort of a raycast check for every single pixel of a 3d game.

------------------
04 3D Studio R4
Sep 23rd/2019

Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?

He could only see the mesh outline of his cup while editing, and he needs to see how the cup looks after rendering and if the computer is only creating the intended surfaces. We don't do that because Maya today already constantly renders our model for us.

Which functions/buttons from 3DS 4 are in Maya too? Name at least 3 similarities.

The ability to create basic shapes like boxes.
The ability to Scale/Move/Rotate objects.
The ability to Mirror objects.

What year is 3DS 4 from? Google / name two 3D games from that year.

It's from 1994. 
Both _Tekken_ by Namco and _The Need for Speed_ by Electronic Arts are 3D games of that year and the beginning of on-going franchises.

Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?

I've used Google SketchUp before. It requires less processing power and is much easier to pick up, but I'm pretty sure it lacks a lot of advanced modeling tools. In recent versions, SketchUp files can now be processed by Unity, but it doesn't export FBX files which we are told to use. And most importantly, you can't automatically triangulate your models in SketchUp. I would personally stick with Maya for the sake of quality.

Source:
https://winworldpc.com/product/3d-studio/4
https://en.wikipedia.org/wiki/1994_in_video_gaming

------------------
06 Midterm Prototype
Sep 30th/2019

I'd personally say step 5 is to most important to me. To me, even you couldn't make a game ready for the game jam competition. Having a game mechanic ready to be used later is always helpful. Actually "winning" a game jam isn't what I would aim for anyway.

My game is to simulate my way to school by bicycle uphill every day back in high school. The player will struggle to continuously peddle, while they have to constantly stop and dodge obstacles at the same time. The player won't be completely knocked out by obstacles but they have to get to school under time limit though.

The road will always be the same every day, but the obstacles will continuously get more absurd with each level. For each, Every run should take at max 2 minutes (else it's game over), so I believe that as long as I place the camera correctly, I won't have to make a lot of buildings. It's the obstacles and physics of the bike that I'm more concerned with.

Besides tinker more with physics, I will have to, for the first time, officially have a UI and have multiple scenes. I've never worked on 3d projects so I doubt my ability to make a build-in cutscene. I will definitely have to learn more about particle effects too (as I planned there to be meteor strikes in the final level).

------------------
06 Midterm Process2
Oct 12th/2019

As I'm told to not use the terrain tool under any circumstances, I instead used Maya to create my track which consists of a starting branch (to simulate how I get out of my Hutong to hit the road), 2 ramp bridges, and several 90° Turns to hide obstacles.

I also modeled the Wheels of the bike, which are believed to be more of decoration instead of for actual colliders, I'm to be honest still wondering if the balancing of the bike should be part of the game.

I've been trying to simulate the balance of the bike with a spring joint but it turned out to be much more unstable than I expected, I'm probably going to control the roll of the bike with transforms instead, I mean it's just Aesthetics for now. 

I might make the game a first-person game to go around building the actual rider too, time is running low.

Now it's definitely the time to implement the realistic peddling system according to the rotation of the wheel. I will have animated UI for that I guess.

I definitely would like some help on the realistic steering, although for now, the transform might do as well. It now also part of my stretch goal.

------------------
06 Midterm Process2
Oct 12th/2019

I fixed the broken model of wheels and managed to make a working turning system in the but bypassing constrained rigid bodies, but instead used a spring joint from above, which also provided this nice little shake while riding the bike. I also improved and revised the track to make it actually 2 min worthy while resetting the checkpoints.

In terms of goals left. Fixing the climbing mechanic is definitely the top concern. I would definitely need to model cars and animated them. I also need to get the slippery ground done but I believe it won't be too hard. UI and sounds would definitely be prioritized. 

------------------
08 PORTS TO OTHER PLATFORMS
Oct 26th/2019

My favorite port of 10 print has to be the Unicode Perl port. I love the diamond shape simply aesthetically. While it's not exactly loyal to the original code. It's smooth connections to me, excels even the original 10 print on BASIC.

An Esolang is an experimental programming language designed not for public usability, but simply as a form of artistic expression or "inside communications". Out of the list of Esolang, my favorite is Befunge. I looked up the language online and noticed how it uses "arrows" like ">" "<" "v" to guide the flow of code, which is really interesting as despite the fact that it's actually a more graphical way to present flow of logic. It doesn't seem more convenient than real java, but its indeed an interesting way of looking at codes.

------------------
09 Prototype
Nov 4th/2019

It's a look and feel prototype. Example 2 is a partial sample aimed to be easily delivered and reviewed by users to make sure a specific (usually important) aspect of the product satisfies the player. Easily installed, and easily rendered to gain quick reactions. This can be done even before all aspects of a product are prototyped. 

Example 10 a look and feel prototype. It's meant to figure out how an architect would carry their laptop around (which has a similar shape of a pizza box), how do they use it, when do they use it... etc without actually having to build the computer.

I essentially already made an example 2 of our Starfox clone. I showed my teammates how our controls currently feel, while we don't have to build everything.

------------------
10 Progress
Nov 11th/2019

Despite having two patients on my team. I'm generally confident about our project in terms of process. I've truly experienced the feeling of being the "tool engineer" of a project. Developing universal prefabs that's easy for others to use and writing manuals is a truly interesting experience. 

I've never felt so lucky about Moduliyzing my player game object and scripts. As I've encountered a major flaw in the design of moving regarding its coordination with the camera. Therefore I've had to rework the motion script, and thankfully, the modular design of my player script made it quite easy. 
I also:
--Modeled and practiced the texturing of explosions and lasers. I liked the way they turned out so far. 
--Made a placeholder functional enemy as Mickey got sick. 
--Made a google sheet that recorded the looks, placement, and behavior of all enemies in our game.

I would say the entire team should start aiding Mickey on the Enemies. We should definitely start modeling some of the enemies. Since I've done enough modeling. I will implement the Sumersalt function together with George.

------------------
11 Noting
Nov 18th/2019

I don't usually comment on my code or does it really casually. But that might be due to the fact that usually work on my own. It was a brand new experience, as I've been the one making placeholder scripts for everyone all the time, and prefab templates. Having overly modular scripts does make commenting codes a bit more complicated, as most codes are only parts of a prefab.
For next week I would really need to get the somersault in, also animate the camera with the boosting and braking.

------------------
13 Explosions
Nov 30th/2019

Before adding anything. I've fixed the bug about how the bullets kept going through targets instead of destroying themselves by making the enemy health system detect bullets. In fact, I made a universal health script from George's script that any enemies can use.
As planned, I've created the explosions for charged laser and bombs. As for the AOE aspect of the explosions. I came up with a surprisingly elegant solution. I simply recycled Sammy's code for bullets, added a few lines of codes and conditions to make each bullet spawn something after they touch an enemy. OnDestroy() is truly a useful method.
Next week, I will be animating more of the enemies and hopefully start modeling the boss.