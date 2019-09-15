# Abigail Yaffe's devlog wiki page.

## Devlog for 9/8/2918
### Which industry role(s) sound the best and/or worst to you?
So I have a lot of interests and I could see myself fitting comfortable into most roles in the industry. I'd be happy either being a creative director or an "underling," as long as I believe the creative director is doing good work. Of course it would take some time for me to get to my ideal position, which is creative director, but these other jobs are the things I think I'd have most fun doing in a meditative, service-giving way. I'm lucky to love so many parts of making games, and all of the things I've listed are things I've tried out on my own before.
The best: art director, animator, composer, writer, gameplay programmer, level designer, creative director, UI designer
Combat designer feels like a silly role to me, that should just go with level designer, I don't think there needs to be a specific "combat designer." It also reinforces the game industry tendency, which I admit to have fallen into myself at times, to have combat as a necessity when making games. I would hate being a QA tester, because I know that if I were one I would probably be doing it for a project I wasn't super passionate about, instead to get experience or connections or money. For core engine programmer... wow I could never do that. I'll stick to pre-made engines or working with my CS friends because like, I struggle with Unity and Gamemaker by themselves I could never do that.
The worst: combat designer, QA tester, core engine programmer

### Which role(s) was surprising, boring, easy, hard, cheap, expensive, or ____?
The "combat designer" surprises and bores me. There are level, game, and systems designers already, combat is like a vestige of a game design not a core part of making any game. This like honestly pisses me off a bit, just thinking about its implications for our society and whatever. The most expensive jobs sound like the UI or lighting ones, probably jobs that require people to make specific textures, also the the core engine programmer sounds expensive to hell and back, just because like... getting someone to make your engine for you? Wow!


## Devlog for 9/16/2019
### Why do we rely on triangles instead of quads (squares) in 3D graphics?
Because a only a plane will always be made between three points on a 3D axis, triangles are safer to use. Four or more points creating a polygon may result in not being just one plane and additional math is needed to be done by the computer in order to render them properly.
### What’s the difference between Painter’s Algorithm vs Z-Buffer?
The way they described it, Painter's Algorithm sort of paints on the planes one at a time with the farthest from the camera first. Z-Buffer I think does something like "initializing all the pixels to infinity" which honestly I can't understand what that even means. And then Z-Buffer also assigns all the planes in the scene to a number and that determines which ones to paint in front of the other ones. Z-Buffer I believe is faster than Painter's Algorithm, which makes sense but also doesn't. It makes sense to me because all the planes are being painted at once, but to me a human the Painter's Algorithm process sounds wildly less complex than the Z-Buffer stuff. Also Z-BUffer has problems with clipping I think because sometimes planes are on the same level and the computer doesn't know which one to paint, it wasn't mentioned that Painter's Algorithm has this problem. 
### What is the surface normal of the floor in Vector3 notation? What is the surface normal of your face?
The surface normal of the floor I bel
### Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"