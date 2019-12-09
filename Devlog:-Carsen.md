# Week 1: The Door Problem

While creating an entire theme song for a door sounds fantastic, I end up being drawn more towards the design and programming-based roles. As someone who likes some of the more technical aspects of programming (but not TOO technical like the engine or tools programmer), I find roles like the level designer or gameplay programmer to be interesting choices for the Door Project. Of course, the dream would be Creative Director, since I would love to be the one to decide on things like the necessity of doors.

There's obviously some of the less popular roles in there, like monetization, and some important ones that you don't always think about, like localization. I enjoyed seeing the roles that had a larger connection to each other, like the chain between the different artist jobs from concept, to the art director, to actually creating the door in game. Overall, I find it very cool that all these different people and roles are able to (usually) end up putting out a door that feels like one cohesive whole.

# Week 2: 3D Graphics Crash Course

We use triangles instead of quads due to their simplicity. They have just enough points to define a plane while being unambiguous to interpret.

Painter's Algorithm takes the distance values of each polygon in the scene and sorts them in a list, and uses this list to fill in each object one at a time in order. Conversely, Z-Buffering does away with sorting the list, and focuses more on the specific pixels themselves- assigning values to each one based on their distance. It is also faster than the PA.

The surface normal of the floor I would think could be something like (0, 1, 0), as long as the light source is directly above the floor. As for a/my face, it seems a bit more complicated since there are so many different angles and contours to consider, but I'm just gonna simplify it and say something like (1, 0, 0)?

One interesting part of the video was where they mentioned anti-aliasing. Honestly, while I knew what it was and what it does, I never really thought too much about the actual process of how the edges are smoothed out. Combined with the explanation of how scan line rendering works, it makes total sense as to how things become jagged and how it's fixed!

**ROBERT: there's actually many types of AA too... MSAA is the common old-fashioned way (https://www.khronos.org/opengl/wiki/Multisampling) but many modern games use TAA (https://en.wikipedia.org/wiki/Temporal_anti-aliasing)**

# Week 3: 3D Studio R4

It seems to me that the user made renders at those points in order to show off a little bit of how the process of modeling works in the program. They kind of did renders at specific steps in the process, like before and after adding lighting, to show off the difference. It also helps to visualize how the model looks when its actually covered with a "surface" and not just a wireframe. In Maya today, it already does some of these steps for us as we create the model, as we can see how the actual 3D object might look instead of being restricted to the wireframe. Otherwise, we don't make specific renders because they can take ages, especially for more high poly models.

A stand-out similarity between Maya and 3DS is the main ways to view and select the elements of the model, like vertex, face, and object displays. It also has the different types of primitive creation tools, like boxes, cylinders, tubes, etc. I'm pretty sure that Maya also has some sort of smoothing tool like you can see in the video around 3:30. 

3DS 4 was released in 1994, the same year as games like System Shock and Doom 2.

I know that Google Sketch-Up is a 3D design/modeling program, but it seems to be more focused on architecture and interior design. I've used it before, and while it is interesting to play around in, it is nowhere near as robust as something like Maya. It's not very good for what a game design student might want to do.


# Week 4: How to do a game jam

I think one of the more important steps is starting with the core interaction in the game. It helps fit into everything else since you can then have more time to test out that interaction and how it feels, plays, and meshes with everything else you put in.

My midterm concept is going to be off of my experiences swiping into the subway station. I always end up having an inordinate amount of trouble swiping my metrocard, from running out of money at the worst times to just getting a string of it asking me to SWIPE CARD AGAIN AT THIS TURNSTILE. Your main task will be to make sure that you can swipe into the station before your train leaves. The world will be just one station, consisting of the turnstile in question, maybe a pay station, and a screen showing the train timings. Hopefully, it won't be too hard to make, the worst part will probably just be perfecting the controls for swiping in order to make it sufficiently wonky while not being too unintentionally clunky.

# Week 5: Midterm Check-In

This past week, I focused mainly on actually prototyping the space that you will be playing in, trying to make a primitive subway station looking place before I model and add the more complex objects with Maya. I also worked on finishing my main swiping mechanic (with just one or 2 bugs to fix, which I will probably seek help with during class) before I work on the actual level design. I have rethought some of the main mechanics for my game, and instead will be focusing more on *getting* to the swiping machine being difficult rather than only the action of swiping itself (which will still not be too easy though). I'm thinking of putting in things like obstacles (mainly people most likely) that will impede your movement through the station to get to your goal.

Overall, I think I am decently on-track with the game even though this week I ended up getting a little less done with the programming than I wished. Once that gets done, however, I think things will come together fast.

# Week 6: Midterm Check-In 2

For this week, I finished building out the map (there's a "train" now!) and am now testing out different avenues for the level design. You can now win and lose the game, as you are racing against the timer before the train leaves. I also added a few subway-goers to the station, who rudely bump you backwards if you run into them, making things harder to get to the turnstile. 

Next week, I'll be looking to add the models I need to the game and to tweak the level design a bit to make things a bit more interesting and difficult. For the models, a nicer subway train, NPC character models, and some decorative elements would be priority. If I have time, I'm thinking of adding a random element to the levels, where every time you load the game the layout and challenges are a bit different. 

Help wise, things are more or less working well. The main bugs that remain are ones that have already been discussed.

# Week 7: 10 PRINT

Critical Code Studies focuses a lot on applying critical theory and close reading, looking at all the different aspects (language, conventions, etc) of the source code of something. Conversely, platform studies looks at the actual hardware and operating system that the program is used on and how those influence how the code is written.

I believe that the 1 is used as a seed for the RND function, which helps makes it produce basically the same output every time it is called.

The result looks very much like a maze, which could be useful to make a game where you want an infinite/very large maze!

# Week 8: 10 PRINT Chapter 25

I think the Perl port looks the best in terms of recreating the original program, although a little squished, and the book affirms this with how the unicode characters approximate the original characters better. Although I am still kind of partial to the PATH implementation, just because it is so insanely different from the original 10 PRINT. I like what the book says on it as well, calling PATH "intentionally perverse" which the program output reflects well.

An "esolang" is short for an "esoteric programming language", which is basically a language that is created to be intentionally weird or subversive of normal programming conventions. The point could be as a statement about programming languages or just as a joke/fun project.

I really like Piet, as would likely be very hard to use, but is a much more visual language than the other crazy ones. This makes it much more pleasing since even if you have no idea what's going on in the program, it is still pretty to look at! 

# Week 9: What do Prototypes Prototype

Example 2 is a type of prototype that focuses on look and feel, as its main goal was to find out whether users enjoyed the feel of interacting with the modeling software and interface, such as with moving a chair around the room.

Example 10 was mainly a rough look and feel prototype. This is because the entire purpose and experimentation behind using the pizza box and such were to measure and approximate how it felt to carry around a laptop of that size and shape.

Our prototype for the final project I think would primarily be a mix of both _look and feel_ and _implementation_. This is because we want to match the actual look and feel of the original game we are cloning, to make it feel as close to the original as possible to the player. It is also partly implementation because we are also taking a look at how exactly the systems we are cloning function and the techniques that were used in the original game, and attempting to replicate them.

# Week 10: Final Project Check-In

I'm feeling pretty good so far about our project, the actual systems and scripted events aren't too hard to program, but there is just a lot of modeling to be done for the many rooms of the game.

This week, I was supposed to get the narration triggers in working order, so when you pass a certain point a certain set of dialogue lines will start playing. 

Next, we need to start doing more modeling and level design work, expanding the level we have right now and adding objects and narration to it as needed. Also possible avenues to do next are recording some dialogue.

# Week 11: Final Check-In 2

Still feeling alright about the project, however we will probably be scaling down the scope a bit more based on the speed we're getting things done. This week I continued grayboxing, however one frustration that occurred recently was that I realized the implementation for the endless hallway section was different than how we initially thought. On further playing of the original game, it is a much more random and modular placement of the different sections of hallway rather than the single hallway block repeating multiple times. So now I'll have to change the level layout to reflect that, and facilitate the functionality of the original better.

# Week 12: Final Check-In 3

I finally finished the grayboxing and basic functionality of our first ending, so now you can walk through the game and get narration and everything up until that point. The more specific scripted elements of the first ending are still needed, and will probably be my next focus so we can have at least one ending as fully implemented as possible. It took awhile to get the endless hallway spawning working properly, but despite a couple small inconsistencies with how the rooms fit together, it works pretty well!

# Week 13: Final Check-In 4

This week, I completed most of the scripted events in the endless hallway ending, and their triggers. I also started experimenting a bit with lighting and some post-processing since I was getting a little tired of the dark lighting-less office! I also got a few textures in as well. I feel like we might have to scale back a bit from the two big endings we had planned, and maybe just do this one big ending and some smaller ones, just due to how time constraints work. Next, I've got one more part to do to get the ending fully scripted, then I will probably look to making a model or two for the game, implementing some more textures, and some more small endings that don't require as much work.

# Week 14: Final Final Check-In Final Real

Next, I'll be aiming to get my model stuff done, as well as the remaining texturing and lighting needed. Also, very importantly, I need to record the narration voice lines! I feel like the project is looking good, I think the look of the game is getting decently close to the original. Unfortunately, we had to cut a lot of the content that we had planned on at the beginning, but that's game dev I guess! If I were to redo this, I think a better organization system for pushing changes might have helped, since we only have one main scene that everyone is trying to access, it gets complicated and a lot of merge conflicts show up due to us not fully communicating when everyone is working in the main scene.