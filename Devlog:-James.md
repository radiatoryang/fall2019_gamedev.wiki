week14:<br>
what are you aiming to do next?<br>
work together to make the transition between intro cut scene to game and also tweak the cut scene.<br>
I also need to work on more modeling and most importantly the humanoid model.<br>
We are not aiming to do a very detailed one but I'm still a little worried about the animation, cause last time when we learned that in class I couldn't get the models to work.<br><br>
we are nearing the end... does the project feel finished? do you see the finish line in sight? why or why not?<br>
I do see the finish line, the game is basically playable but still needs a lot of models, and if there is time more detailed textures. <br><br>
if you had to redo this project, what is one thing you would've done differently?<br>
One thing I would've done differently is maybe to cut down an ending and focus on only one ending. I am happy that we have two implemented but if there is only one maybe we can push to make the game more exact to the original one.<br><br>
***
week13:<br>
what tasks did you complete over this past week?<br>
I did the stairs model and pro built the basement level prefab.<br><br>
what are you aiming to do next? why?<br>
Modelling!! Cause we have little done.<br><br>
how do you feel about progress on the project? has it been slow or fast? why or why not?<br>
Pretty good, the game is basically playable, I guess it is because we scoped it right.<br><br>
***
week12:<br>
what tasks did you complete over this past week<br>
This past week I studied how to do a cut scene with timeline and cinemachine and put together a rough opening cut scene.<br><br>
what are you aiming to do next<br>
I am aiming to do a lot of modeling.<br><br>
how do you feel about the project<br>
The core mechanics are pretty much done, so I am not too worried. Just gotta do lots of modeling.<br><br>
did anything surprise you in the past week<br>
After I updated Unity my Visual Studio Code doesn't work anymore, so I reinstalled Visual Studio. Also, I found that the asset store in the Unity editor is actually pretty old and many assets stopped updating on it, instead I need to download from another place.<br><br>
***
week11:<br>
I have done the scripts for character movement, the mouselook, the elevator, and the stairs. The elevator script is built on Lianna's button script which lets the player presses a button and a sound is played. In the script for the elevator, I set it up so once we integrate the levels together the speed and the distance it moves can be changed easily. For the stairs script, I am using a trigger collider and the script to detect if the player is going up or going down, if the player is going down then a downward force is applied to the player to keep the camera on the ground, if otherwise then there won't be a force applied since we want the player to go up and go down the stairs with same speed. Also, the trigger is for detecting if the player is staying still on stairs, if so then it locks the player position since the character would slide down the slope.
***
week10:<br>
how do you feel about the project?<br>
pretty good I should say, the door is getting to work, the dialogue is working, just need to figure out some side systems like the elevator and the triggers for doors.<br><br>
what are you supposed to do for this week?<br>
I am supposed to do the elevator and also start working on the models.<br><br>
what needs to happen next? what is most important to do?<br>
models! lots of them. Also need to continue to tackle the walk script.<br><br>

***
week9:<br>
what type of prototype is example 2, and why?<br>
It is a look-and-feel prototype because it was used to test if the handle box interface was promising.<br><br>
what type of prototype is example 10, and why?<br>
It is also a look-and-feel prototype because it was used to test what form the interactive artifact should have, and was given to an architect to carry it around.<br><br>
what kind of prototype are you making for the final project, and why?<br>
We are making an integrated prototype for the final project because we need to clone all the criteria like the player should play the game the same way as the original game, the clone should also look and feel the same with the original game as close as possible, and though we don't need to clone the implementation of the original game, we need to figure out ourselves how to make the actual clone.<br><br>
***
week8:<br>
Which of the ports do you like most? What does the book say about it?<br>
I like the third one which is done with PATH. It says the code to realize the maze is itself a maze. It is very interesting, partially because it is a very interesting programming language.<br>

What is an "esolang"? What's the point of an esolang?<br>
An "esolang" is an "esoteric language", a programming language that was created to be fun and interesting and confusing at the same time. To test the limit of programming language design and comment on the programming language.<br>

In this list of esolangs, which is your favorite / which is most interesting to you? Why?<br>
There are a few that I like, but my favorite may be Pikachu due to the short but great description.<br><br>

***
week 7?:<br>
What is the difference between platform studies and critical code studies?<br>
Platform studies focus on the platforms that the codes run, while CCS looks at the full context of the source code.<br>

In the “RND(1)” in 10PRINT, What does the “1” do?<br>
It is a seed for generating a set of random numbers.<br>

What does the 10PRINT result resemble? How would you use it for a game?<br>
A maze. Maybe I can use it to generate a map.<br><br>

week 5:<br>
what did you do last week?<br>
I finished the basic gameplay. Details are in my commit messages.<br><br>
what are you going to do next? <br>
I am going to first fix some issues from the playtest. Then change the place holder art with actual art. Finally if there is time I would add simple animations, maybe. <br><br>
what do you need help with? are you going to code help desk or 3D art help desk? <br>
Currently I am good. <br><br>
how do you feel about your progress so far? <br>
I can say I am not too worried based on feedbacks from playtest.
***
week 4:
***
1. which of Michael Brough's steps seem most important to you? why?
***
Step three seems the most important because the two times I was at a game jam the programming part was the last to consider.
***
2. so... what is your midterm game concept? (2-3 sentences maximum)
***
So... I was thinking about a rhythm game in which you make plastic models, but then I figured that game should be 2D. I am thinking about a game in which the character sits in front of a PC, doing things on the screen and off the screen. Should be fun.
***
3. what will happen in it? how big will your game world be? can you build all that?
***
The player can open Unity, maybe Github, experience Windows update and feel the frustration of making a video game while more interactions with the off-screen objects unlock. It should be a relatively small world but with many objects and actions. Maybe.
***
4. what will be hard to make? foresee any difficulties? what do you need to learn to do?
***
Animations I guess. I haven't done any 3D animation in Unity.
***
week 3:
1.because the user can't see the render right away as we can in Maya.

2.scale, move, and rotate

3. 1994. FF7 and Donkey Kong Country

4.Zbrush. I saw many games used it, maybe it's powerful?

week 2:

//Why do we rely on triangles instead of quads (squares) in 3D graphics?
Because three points in space unambiguously define a plane.


//What’s the difference between Painter’s Algorithm vs Z-Buffer?
Painter's Algorithm first sorts the polygons according to their distance, then render the polygons from the furthest to the nearest; Z-Buffer stores all the distance in each pixel, then compare the distances stored in each polygon and replace the higher distance with a lower one, finally, it renders the polygons based on the distance on each pixel.


//What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?
It is the 3d direction the polygon faces. (0,1,0); It is perpendicular to my face.


//Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
I love the part where the video showcases the back-face culling with Rainbow Six: Siege. That makes so much sense as it reminds me of all the bugs I encountered when playing Ubisoft's games and explains many of them. Still, I have no idea why the character models can be distorted so badly sometimes in the game.

> **ROBERT:** keep in mind that Ubisoft devs are professionals who know about the bugs! but they have to spend time on what the company says is important, and what's important is new DLC! it's not their fault! they wish they could fix bugs too


----------------------
week 1:

Though the roles sound oversimplified to me and I guess they can be very different in different companies, I feel like Creative Director is my favorite. Though the names of Combat Designer and System Designer really interest me, their examples in the blog sound not that exciting. I thought a System Designer should be designing systems like designing a system based around the door mechanic in the game, but it sounds more like a numerical designer who balances the game through numbers. And the Combat Designer sounds like a level designer who, in my previous knowledge, arranges the layout of the level and the enemies. I thought this role was supposed to design the combat system, which I am very interested in. I am definitely not a programmer, and I am not very into music and making graphic assets, but I do like deciding and controlling the tone and the major systems when making a game. So I guess my ultimate goal is to be a director or something like that.