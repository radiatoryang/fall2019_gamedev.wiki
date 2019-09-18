Week 2 - "3D Graphics - Crash Course Computer Science #27"

_1. Why do we rely on triangles instead of quads (squares) in 3D graphics?_
Simplicity. Three points in space can clearly define a single plane. Squares and other shapes with more sides have multiple possible planes. 

_2. What’s the difference between Painter’s Algorithm vs Z-Buffer?_
The Painter’s Algorithm: organises and render all polygons in a scene from farthest to nearest. Alternatively, Z-Buffering is faster and keeps track of the closest distance to a polygon for every pixel on the screen. It works similarly to Scanline rendering but instead of filling in the pixels, it records the distance of the polygon with the Z-buffer distance. Furthermore, it also tests to see if a specific pixel would even be visible in the scene. 

_3. What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?_
The surface normal of the floor is the perpendicular axis: the y-axis. In Vector3 notation that would be (0, 1, 0). The surface normal of a face is the perpendicular axis. 

_4. Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"_
I didn't know there was such thing as a "Painter's Algorithm". And I'm curious about how Z-Buffering works when it comes to the "pixels that don't appear in a scene". What if the camera shifts around and a pixel that previously wasn't seen comes into view somehow? How does the algorithm deal with that? 

**(ROBERT: the game engine synchronizes z-buffer refresh rate + your display refresh rate... when these are out of sync, you actually get screen tearing, which is what "VSync" solves... see https://www.digitaltrends.com/computing/what-is-vsync/ .... this isn't a GPU problem necessarily, it's an architectural problem of how graphics work)**

* * * * *

Week 1 - "The Door Problem"
1. Which industry role(s) sound the best and/or worst to you? 
They all sound a little bad and good in many ways. 
The Creative Director simultaneously sounds like the worst and best role because it involves making decisions which will impact everyone in every department but also might be a little bit easier because as things change over time, artists, programmers, etc… will have to constantly be going back and changing their hard work. For example, if the art director part way through decided that they wanted another style of door, that creates a whole extra set of work for the environment artist and animator. 

2. Which role(s) was surprising, boring, easy, hard, cheap, expensive, or…? 
Monetisation Designer was not as much surprising, but sad to admit that it’s needed. Everything feeds back to the money machine.  
I used to see QA as an easy role, but after some time testing my own games and other peoples, I’ve come to realise that it’s not too easy thinking about all of the things that could potentially break the game. I certainly wouldn’t think to throw a grenade at the door if this article hadn’t listed it. 
