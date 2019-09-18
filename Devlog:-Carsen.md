# Week 1: The Door Problem

While creating an entire theme song for a door sounds fantastic, I end up being drawn more towards the design and programming-based roles. As someone who likes some of the more technical aspects of programming (but not TOO technical like the engine or tools programmer), I find roles like the level designer or gameplay programmer to be interesting choices for the Door Project. Of course, the dream would be Creative Director, since I would love to be the one to decide on things like the necessity of doors.

There's obviously some of the less popular roles in there, like monetization, and some important ones that you don't always think about, like localization. I enjoyed seeing the roles that had a larger connection to each other, like the chain between the different artist jobs from concept, to the art director, to actually creating the door in game. Overall, I find it very cool that all these different people and roles are able to (usually) end up putting out a door that feels like one cohesive whole.

# Week 2: 3D Graphics Crash Course

We use triangles instead of quads due to their simplicity. They have just enough points to define a plane while being unambiguous to interpret.

Painter's Algorithm takes the distance values of each polygon in the scene and sorts them in a list, and uses this list to fill in each object one at a time in order. Conversely, Z-Buffering does away with sorting the list, and focuses more on the specific pixels themselves- assigning values to each one based on their distance. It is also faster than the PA.

The surface normal of the floor I would think could be something like (0, 1, 0), as long as the light source is directly above the floor. As for a/my face, it seems a bit more complicated since there are so many different angles and contours to consider, but I'm just gonna simplify it and say something like (1, 0, 0)?

One interesting part of the video was where they mentioned anti-aliasing. Honestly, while I knew what it was and what it does, I never really thought too much about the actual process of how the edges are smoothed out. Combined with the explanation of how scan line rendering works, it makes total sense as to how things become jagged and how it's fixed!

**ROBERT: there's actually many types of AA too... MSAA is the common old-fashioned way (https://www.khronos.org/opengl/wiki/Multisampling) but many modern games use TAA (https://en.wikipedia.org/wiki/Temporal_anti-aliasing)**