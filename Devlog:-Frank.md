# **Week1**
**Which industry role(s) sound the best and/or worst to you?**  
It appears to me that the simple formation of a door is pale, pointless, dead - whatever word choice to make it feel useless - until a purpose is given. And, from the reading, "Writer" resembles the closest role to interpret that meaning. A story-teller, a creator of emotions and the strings attached to that complicated web that defines this door... Would it be the symbolic door of Sherlock Holmes that writes "221B Baker Street"? Or, a trick-or-treat dead end for a scary Halloween?

**Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?**  
I believe that each individual who contributed to a collective project deserved recognition and appreciation. Does that sound familiar? Yes, I've been working in a position where like-minded people call me "Chief Inspector" - I suppose it is a small studio equivalent of "CEO". Seriously, I didn't want to be called a "CEO" over 6 people, that's a larger corporate thing - and I think this role is rather interesting and expensive. How so? Well, I have to manage people on their schedules - when-to-make-what kind of thing - as well as writing their paychecks. A smaller boat is surprisingly easy to tilt, you write and communicate in great detail to help create the ultimate agenda, and people will be happy to follow it. Not much office politics and all that shady stuff. I loved that environment.  
# **Week2**
**Why do we rely on triangles instead of quads (squares) in 3D graphics?**  
It is the simplest way to create a plane. Also, there is no other option to render a plane with only 3 dots. Thus, 3 became the perfect and minimal answer for 3D graphics.  
**What’s the difference between Painter’s Algorithm vs Z-Buffer?**  
Painter's algorithm uses scanline to fill in polygon one at a time from the farthest to the closest. Whereas the Z-Buffer sets the background as infinite, and fill in each polygon with a number, smaller one always replace larger one to form a distance.  
**What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?**  
The direction a polygon faces (forward, left, right...) is called the surface normal; thus the floor's surface normal would be upward, whereas my face's surface normal would be forward.  
**Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**  
I was wondering how those crazy bugs in Zelda, CS:GO, Rainbow Six where you can indefinitely free-fall happened. Now I know they were caused by back-face culling.

> **ROBERT:** physics freefall bugs aren't exactly caused by backface culling though, but it's sometimes related... if you want to learn more about game physics, see: https://www.toptal.com/game/video-game-physics-part-ii-collision-detection-for-solid-objects (it's more about penetration depth / bugs with the pushback vector)

# **Week3**
**Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?**  
To make the wireframes a visible object. Nowadays I think the render in Maya works in real-time, so we don't have to manually click "render" to manifest the object.  
**Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.**  
Auto Smooth in 3DS vs. Smooth in Maya, Grouping elements, Selecting either face, element, or object.  
bonus: in Maya, the Lathe tool is called "Revolve"... here's a tutorial on how to use it:https://www.youtube.com/watch?v=JYTCtUn_WGc  

**What year is 3DS 4 from? Google / name two 3D games from that year.**  
1994. Doom II. Donkey Kong Country. ->  Changed to Tekken on Lecture.  
**Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?**  
Sketch Up is a relatively intuitive 3D modeling software that was mainly used for construction and architecture. But I got to know it through the UCBerkely summer school program. It seems they want to use Sketch Up for educational proposes. I would like to use it because it is simple, but maybe for animation and video games I would rather use Blender or Maya. Max is cool but I work on both PC & Mac platform, making it difficult to port projects through different computers.

# **Week4**
**which of Michael Brough's steps seem most important to you? why?**  
I think step 6 is pretty sick. Not catching up to the original idea due to lack of time and an underestimation of efficiency is a norm in making games(or anything!) in a fixed timeframe. I think maybe still have to think big and choose what to drop. If the world is perfect so that there is no sorrow, war, and poverty, I wouldn't have to drop any idea neither.  
**so... what is your midterm game concept? (2-3 sentences maximum)**  
I was originally thinking about making a game regarding my child experience of a brain surgery I took. It was really personal and a strong story to tell. This is not a game that meant to disgust people with blood and organs, it is rather emotional, imaginational, and aesthetical.   
**what will happen in it? how big will your game world be? can you build all that?**  
The main control would be moving around in a 2.5D "world" (the hospital ward), main control would be "shrink" into picking up items and pass it to a surgeon. I think to model the basic medical tools and the characters in a low poly kind of way don't cause too much turmoil to my brain cells.  
**what will be hard to make? foresee any difficulties? what do you need to learn to do?**  
I think the most difficult part would be the characters. A ward can't only have 1 surgeon and 1 nurse. I will also have to make their action look animated. 

# **Week5**
**what did you do last week?**  
I mainly focused on figuring and scripting out how to pick up items in a working & smooth way. Also, I titled the camera angle to the preferrable view while configuring the input for the player. The player can jump, move, pick up, drop, and use doors. (Doors! Whoo!)   
**what are you going to do next?**  
I will make an actual level(or scene since there is no conventional 'level1' 'level2' in my game.) with all the mechanics working.  
**what do you need help with? are you going to code help desk or 3D art help desk?**  
I think so far so good. I will get help when necessary.  
**how do you feel about your progress so far?**  
Feels like moving in the right direction.

# **Week6**
**what did you do last week?**  
At this point, I'm really feeling the advantage of keeping the project small and concrete. In the first week, I remember I thought of all the fancy things I wanted to put into my game then burst into frustration because there is no time for actually finishing them. For the last week, I've done all the basic functions, as well as giving the "ugly" game a start and finish. In a sense, this game is functionally complete, which clings to the requirement.  
**what are you going to do next?**  
For next week I'm planning on art passing the entire project (while, it's about to due, after all). I kept a list of things to model when doing this week's work so that I won't miss an object or two.
**do you need any help with anything? did you go to code help desk or 3D help desk?**  
So far so good. I did have a lot of questions but Google answers them before I made it to the help desk, which is fantastic.  


# **Week7**
**What is the difference between platform studies and critical code studies?**  
CCS utilizes critical theories to explain the source code of a computer, using methods such as close reading while considering its historical, biographical, and social backgrounds; However, platform studies focus on the platform in which the code is written. Such as hardware systems, operating systems, or virtual machines.  
**In the “RND(1)” in 10PRINT, What does the “1” do?**  
"1" is a 'seed' for the random number function. It ensures the random sequence is deterministic.  
**What does the 10PRINT result resemble? How would you use it for a game?**  
The result seems similar to int = Random.Range(0,1) if(1) print '/'; if(2) print '\' as in Unity C#. I think it's great for world generation such as Minecraft or whatnot.  
# **Week8**
**Which of the ports do you like most? What does the book say about it?**  
Even though the functionality is not hard to copy, it's not going to be an easy port as 10 Print requires the precise font to from its world. Different systems will have different default fonts and each of them rotates a bit different from each other. I like the Javascript one. The book tells us about the tweak of using Unicode characters, which I thought was pretty cool.  
**What is an "esolang"? What's the point of an esolang?**  
Esolang is to test the boundaries of a programming language. The whole point is to experiment with different kinds of programming art styles of a language.  
**In this list of esolangs, which is your favorite / which is most interesting to you? Why?**  
I think Brainfuck is pretty cool. Not only it has a cool name but it also embodies the soul of an esoteric language: weirdness and obfuscated.  
# **Week9**
**what type of prototype is example 2, and why?**  
Example 2 is a perfect expression of a look-and-feel model. It discovers the appearance of the handle box so that the users can get quick feedback back to the designers.  
**what type of prototype is example 10, and why?**  
This is a look-and-feel prototype as there is less of a functional and role aspect. The pizza box inspires the new portable design of a personal computer for a specific user base. It constructs the elementary shape and form of the product design.  
**what kind of prototype are you making for the final project, and why?**  
Our project is a heavily functionality-leaned prototype. It unfolds the implementation facets of the game as we made it systematically functions pretty much playable just like the real game.  
# **Week10**
**how do you feel about the project?**  
It's been a very marvelous journey working with team members using Github the first time. It opens the door for a newer level of collaboration. In the past projects, I used to share the file through Google Drive to other programmers, which slows down the progress and doesn't allow us to work at the same time. I ❤️ Github.  
**what are you supposed to do for this week?**  
I'm supposed to continue working on the functionality aspect of the game. I made the enemy AI and now worked out the pick-up system.  
**what needs to happen next? what is most important to do?**  
The next step is to focus on the feel of the game. To model and do art regarding the graphics of the game. Apart from that, another important nuance is to tune the attributes to a smoother experience.  
# **Week11**
**what tasks did you complete over this past week?**  
I've tried to do the 2D drawing of the facial pixel artworks and wrap up the code regarding weapon switching. However, it appears that I might not be the best candidate to draw 2D arts. I, therefore, told my teammates that I will move on to the 3D modeling of things.  
**what are you aiming to do next?**  
I'm aiming to bring finished 3D models to the table next time. And we will talk about what else have to be coded, considering our system should already be done.  
**how do you feel about your progress / project?**  
I feel a bit overwhelmed by the artwork. I'm worried about the fact that Abby is the only one on our team who can do 2D art well. Perhaps, we should reconsider our priorities.  
# **Week12**
**what tasks did you complete over this past week**  
I've done two guns and finished the damage system. Those guns are maybe too realistic for the game, I made the texture in a way so that it resembles the look and feel of real metal. Also, I've done the UV mapping prior to the material photoshopping. I created some scratch effects for the gun so they don't look like toys.  
**what are you aiming to do next**  
Next week, I will continue my 3D modeling journey and craft more items for art-passing the project.  
**how do you feel about the project**  
I think apart from the fact that I might have spent too much time on the details of the guns, the project is progressing like never before. We have to keep up and we are fine.  
**did anything surprise you in the past week**  
Yes, gosh, I think the guns I made are beyond my imagination. I want to 3D print them since they look so nice to me. Hopefully, it will look good to our players as well.   
# **Week13**
**what tasks did you complete over this past week?**  
I was working on fireball assets, lighting in-game, and level textures. We have a nicely organized to-do list on Slack, I found it very handy.  
**what are you aiming to do next? why?**  
I'm aiming to finish texturing the health pack, etc, since I've done UV maps and stuff, which gives me a productivity advantage over the other members. (so that I'm suitable for the job)  
**how do you feel about progress on the project? has it been slow or fast? why or why not?**  
It's been a rather normal week. Things are on track. The game should be 90% ready by next week! To define 90%, I meant all the functionalities and art-passes done, only tunning left!  
# **Week14**
**what tasks did you complete over this past week?**  
Finished the touch-up and applied the texture. I've also helped to resolve the collider leftovers after the separation of the level model into pieces.  
**what are you aiming to do next? why?**  
We as a group are trying to get the first WebGL version built. I will help with whatever needed basically.  
**how do you feel about progress on the project? has it been slow or fast? why or why not?**  
The game is pretty much finished I would say. But, at the same time, it seems there are a lot of small details being ignored. I can't tell which things are ignored but just feeling like it. Maybe it's better phrased to say "I'm anxious."  