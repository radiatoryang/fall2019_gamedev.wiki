# Devlog 14: December 9, 2019

* **what are you aiming to do next?**

I intend to do some last bug tests, as well as wrap up things that aren't yet finished, like voice acting and certain cutscenes.

* **we are nearing the end... does the project feel finished? do you see the finish line in sight? why or why not?**

It does feel like it is nearing the goal my group set out to accomplish at the beginning of the project, so yes, it does feel somewhat finished. Although I wish we could have done more, I am happy with what we have and believe that we will be able to finish at a level we are all happy with.

* **if you had to redo this project, what is one thing you would've done differently?**

I probably should have made better attempts to map out the playspace of the game, so I could've avoided having to re-adjust everything partway through like I did earlier in the project.

# Devlog 13: December 2, 2019

* **what tasks did you complete over this past week?**

I personally was able to wrap up some programming in the endings, and mostly model the in-game structures that I am responsible for. I also Maya-modeled two prop objects.

* **what are you aiming to do next? why?**

I want to shift the group's focus to modeling, as there is a lot to do in that department. Now that most of the programming is done, I want to start cleaning up the game's presentation.

* **how do you feel about progress on the project? has it been slow or fast? why or why not?**

Progress started out fairly fast, I think, but gradually slowed as we had to do remodels and make adjustments. Now I think is the time to start speeding up again, because there is still a lot to do and we are further behind schedule than I would like us to be at the moment.

# Devlog 12: November 20, 2019

* **what tasks did you complete over this past week**

We managed to set a standard for the size of our ProBuilder walls, as well as make a basic version of the most common wall's texture. I coded in some more scripted events involving the second ending we are doing, but it is not finished yet.

* **what are you aiming to do next**

Add in the rest of the walls and textures, and program in the second ending. We also don't have many models yet, so shifting focus to 3D modeling might be a good idea.

* **how do you feel about the project**

I feel we are doing well. I think we're a little behind compared to my expectations, but not to the extent that it will cause an issue.

* **did anything surprise you in the past week**

Not really, everything is going normally as far as I can tell.

# Devlog 11: November 18, 2019

* **OPTION A: regular devlog entry... what tasks did you complete over this past week, what are you aiming to do next, and how do you feel about your progress / project?**

* **OPTION B: code review prep... summarize what each of your C# scripts does, and how the different C# scripts interact during the game (do you have any manager scripts? which scripts activate other scripts?)**

I have thus far made 6 different scripts for my project. JumpToEnding is a simple Dev Tool designed to jump the game forward to a certain ending for testing. DoorState is placed on doors, that activate whether or not they are in a "closed" or "open" state, and what angles there are for either. EventTriggers are invisible objects that activate scripted events when the player reaches them, such as dialogue and changing door states. The DialogueManager takes in dialogue and subtitles in the EventTriggers and plays through them. Finally, MariellaCutscene is placed on the Camera of said cutscene and slowly rises and fades in/out depending on what line the DialogueManager is on.

# Devlog 10: November 11, 2019

* **how do you feel about the project?**

So far, I feel pretty good. I think my group is on the right track and we are making good time. We have a clear vision of where this project is going to go, so all that's left now is to execute it.

* **what are you supposed to do for this week?**

I'm going to continue working on the layout of the main office area, creating more triggers for dialogue and other scripted events.

* **what needs to happen next? what is most important to do?**

We need to start modeling the various props within the office, as well as set up the triggers so that they work properly. Once we have our two endings working, we can see about stretch goals to include more endings, but that all depends on our timing.

# Devlog 9: November 4, 2019
* **what type of prototype is example 2, and why?**

Example 2 is a look and feel prototype, because it focuses on user interface and experience to gain feedback from a general audience on the look and feel. The programming was done in the service of this type of prototype and does not seriously explore the possibilities of the object's greater implementation.

* **what type of prototype is example 10, and why?**

Example 10 is a look and feel prototype, because it roughly is used by a general user as a placeholder for a laptop, to inform designers if a design based on the box is efficient or not, or if any adjustments need to be made to their own design.

* **what kind of prototype are you making for the final project, and why?**

The prototype my group is working on this week for the final project is primarily an implementation prototype, because we are designing systems that interact with the greater game environment. We are not focusing on trying to make the environment look or feel the way we want it to eventually be, nor on the role that interaction with the game would have.

# Devlog 8: October 28, 2019
* **Which of the ports do you like most? What does the book say about it?**

My favorite port is probably the Unicode Perl one, which can use certain characters to more-or-less recreate the Ten Print maze. The book said of ASCII Perl that its difference in kerning makes certain combinations of slashes wider than others, disrupting the clean connection of the maze being constructed. Printing the Unicode characters 9585 and 9586 in lieu of the slashes and telling Perl that it can output in Unicode makes a much more visually appealing image.

* **What is an "esolang"? What's the point of an esolang?**

An "esolang" or esoteric language, is created to test the limits of programming language design and comment on programming languages themselves. It strives for universality while being syntactically constrained. The point of an esolang is to confuse and amuse, giving it an intriguing property without necessarily understanding how the program works.

* **In [this list of esolangs](https://en.wikipedia.org/wiki/Esoteric_programming_language#Examples), which is your favorite / which is most interesting to you? Why?**

I think my favorite is ArnoldC. Creating a language based off of an actor's one-liners sounds incredibly fun, and potentially even more so when writing off of it. Especially if that actor is Arnold.

# Devlog 7: October 21, 2019
* **What is the difference between platform studies and critical code studies?**

* **In the “RND(1)” in 10PRINT, What does the “1” do?**

* **What does the 10PRINT result resemble? How would you use it for a game?**


# Devlog 6: October 15, 2019
* **what did you do last week?**

After redoing my player's jump so it is more accurate, I added a function for my player to pick up and throw objects (thank you to Frank for the help), with force of the throw being dependent on how long the mouse is held down before releasing. I also created a target dummy that can detect whether or not the player got a body or head shot.

* **what are you going to do next?**

I am going to add in more than one target, and hopefully figure a way to get them to throw objects back at me. A stretch goal would be to add in mechanics for catching, but that's not at the top of priorities at the moment. After that, I should be able to create win or lose states.

* **do you need any help with anything? did you go to code help desk or 3D help desk?**

I might need help with creating the AI that will throw the balls at my player, requiring need of the code help desk. I don't think that I need help from the 3D desk this week, as I will not be implementing any Maya objects in the game yet.

# Devlog 5: October 9, 2019
* **what did you do last week?**

Last week, I had begun creating basic movement as well as a jump function, although the latter needed some work. I got help this week on how to make a better jump for my character.

* **what are you going to do next?**

I am going to implement my character's throw function, and hopefully begin on creating the AI that will throw objects at me.

* **what do you need help with? are you going to code help desk or 3D art help desk?**

The AI is likely something I will need help with, which would require me to visit the code help desk. Because my meshes in this game will be relatively simple, I don't think I will need to visit the art help desk this week.

* **how do you feel about your progress so far?**

I'm a little worried, because I wasn't entirely sure I could pull off the scope of the project within the amount of time I have. But I am still more than willing to try, as long as I can put my mind to it.

# Devlog 4: September 30, 2019
* **which of Michael Brough's steps seem most important to you? why?**

I think Step 10, the last one, is the most important, because it speaks to the nature of the creative process. If things are going well, then keep on working until it's complete; prioritize making a good game over constraining yourself based off a deadline.

* **so... what is your midterm game concept? (2-3 sentences maximum)**

My concept is you are a camp counselor playing dodgeball with against a small army of children, throwing balls at them and dodging what they throw back at you.

* **what will happen in it? how big will your game world be? can you build all that?**

You will be able to pick up and throw dodgeballs, and you must avoid the balls being thrown at you. The game world will be pretty small, with the arena being a tiny fraction of a soccer field. I don't think building the actual area will be too challenging.

* **what will be hard to make? foresee any difficulties? what do you need to learn to do?**

Programming the AI to throw the balls back at you will be difficult, not to mention getting my own player character to pick up and throw things is something I need to learn how to do.

# Devlog 3: September 23, 2019

* **Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?**

While the user is working in 3DS 4, the 3D objects viewed have wireframes only, perhaps due to the limited ability computers had at the time to display a full render constantly while editing. In Maya, we now have the ability to fully view a 3D object from every angle, and in a more complete form than just the wireframe. This speaks to the advancement of the software along with technology, which is now at the point where constant renders are unnecessary to see an object in its near-completed state.

* **Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.**

The Move, Rotate, and Scale tools were all visible in 3DS 4. The option to view a 3D model through a four-angle camera in Maya also seems to be the _only_ way to do so in 3DS 4.

* **What year is 3DS 4 from? Google / name two 3D games from that year.**

It was released in 1994. 3D games also released that year included _The Elder Scrolls: Arena_ and _System Shock_.

* **Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?**

_Autodesk Fusion 360_: It seems to be primarily used to model objects for 3D printing, thus it is probably used mainly by people who make 3D prints. If I were in a situation where I needed to 3D print something (merchandise?) then perhaps I would consider taking time to learn Fusion 360.

# Devlog 2: September 16, 2019

* **Why do we rely on triangles instead of quads (squares) in 3D graphics?**

For simplicity: three points in space define a plane and are the minimum amount of points required to do so.

* **What’s the difference between Painter’s Algorithm vs Z-Buffer?**

Painter's Algorithm sorts the order of polygons in the scene from farthest to nearest, then fills each polygon one at a time in the same order. Z-Buffer doesn't sort any polygons; it initializes every pixel in the scene to infinity, then checks the distance of a polygon versus what is in the buffer. It records the lower of the two values, which is always the polygon's. Then it moves on to the next in the list and does the same, and whether or not this polygon's distance is farther or nearer the previous one it overlaps will determine if some of the pixels will be behind or in front.

* **What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?**

The surface normal of the floor in Vector3 notation would be the Y-Axis. The surface normal of my face would be whichever axis is perpendicular to it.

* **Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**

I thought the section on wireframe rendering and the use of triangles for simplicity's sake made a lot of sense, since it seems like the most logical way to reduce processing power needed to render the object. The concept of Z-buffering was a little confusing, although I can see its purpose as a more efficient method of polygon sorting than the Painter's Algorithm.

> **ROBERT:** images of a ZBuffer (aka depth buffer) might help you realize too... white means closer, black means further (usually) https://www.google.com/search?q=zbuffer&source=lnms&tbm=isch

# Devlog 1: September 9, 2019

**Which industry role(s) sound the best and/or worst to you?**

The idea of being a Creative Director sounds exciting to me, even if it is a currently far-off prospect for a student. Being the person guiding a game according to your own vision sounds equally tantalizing and intimidating. Being a composer or a writer both also personally appeal to me, as I have interests in both disciplines and have utilized these interests in my past game creation. Being a QA tester sounds like the worst to me, due to the mundane nature of the work and the unfortunate lack of respect that QA roles tend to receive in the industry in general. 

**Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?**

A non-creative role, such as legal, monetization, or usability researcher sound boring to me, as someone who wants to maximize creative input in whichever job I end up in. The roles of PR, community manager, and customer support also sound stressful to me, as I personally am not someone whose strengths lie in engaging with large numbers of other people, whether online or in person.