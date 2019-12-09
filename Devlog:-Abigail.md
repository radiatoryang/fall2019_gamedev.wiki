# Abigail Yaffe's devlog wiki page.

## Devlog for 9/8/2019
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
The surface normal of the floor I believe would be the y-axis, which is really interesting to think about in terms of vectors with real life physics as well, because there is a similar nomenclature with physics and gravity and such. Of my face, I guess the surface normal would be perpendicular to whatever triangular plane was chosen on my face.
### Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"
I think I was really confused by Z-Buffer, but the more I think about it, the more it makes sense, as it would be really slow for the computer to draw one at a time every single little plane instead of just storing the plane points as data and being like "boom!" Another thing I thought, that doesn't need to happen: anti-aliasing. This is probably a really unpopular opinion, but like, I think art styles that work with, instead of against, anti-aliasing could be so cool and creatively powerful. I have a tendency to always question whenever people are like, "my art style is realism" because that's literally impossible, like attempted realism is a lens to look through as well. So I'm drawn to older stuff like pixel art but I've never really been artistically touched by good 3d pixel art and that is an avenue that I could explore. Maybe I need to play more games and actively look for that.

> **ROBERT:** images of a ZBuffer (aka depth buffer) might make more sense... white means closer, black means further (usually, sometimes it's the other way around) https://www.google.com/search?q=zbuffer&source=lnms&tbm=isch

## Devlog for 9/23/2016
### Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Maya today?
I'm assuming the user renders the models at those times so they can check out how the final project looks with the applied textures and camera angles. In Maya, it us much easier to see quickly how the final product looks because it is shown in the engine itself while you're working on it/textures can be applied while you're working on it, smoothing and polygons can be shown while you're working on it.
### Which functions / buttons from 3DS 4 are in Maya too? Name at least 3 similarities.
Under the "Objects" tab there is the "move," "rotate," and "scale" buttons, all paramount to the Maya toolkit. Although for 3DS I believe that these may only apply to whole objects whereas with Maya you can do this with objects, edges, vertices, and planes. There is also the "auto smooth" button which if I remember correctly Maya has and uses. Finally, in 3DS you can create Boxes, which I assume are pretty similar to cubes, other than the fact that the process of creating them on the screen is a little more memory-based in 3DS and a little more intuitive in Maya.
### What year is 3DS 4 from? Google / name two 3D games from that year.
3D Studio R4 I believe was released in 1994, as was Donky Kong Country, a game infamous for its high quality 3d art at the time. Another game that looks like it used 3D graphics that was released in 1994 is System Shock. Also, Earthbound was released then, but no way does that use 3D graphics. I personally think my favorite 3D art game from that era is Grim Fandango, but that was a little later being made in 1998.
### Google any 3D modeling tool other than Max, Maya, or Blender. What's it called? Who uses it? Would YOU want to use it?
There's ZBrush, which I think is the descendant of Sculptris or by the same company or something. I believe a lot of AAA games use it, as it says on Wikipedia that it's use for "high poly" models, notably used by Epic Games and EA. ZBrush I guess is for the really high quality stuff. I would like to use it if I were working for one of these companies, but for solodev I don't know if my style really needs super high quality models, I sort of like working with stuff that looks like it could be from older eras when I'm doing art direction, sort of like purposefully-placed low-poly.

## Devlog for 9/30/19
### which of Michael Brough's steps seem most important to you? why?
"2) Believe that it's a real game. It already exists, in a sense; games are mathematical objects, they have independent existence in the Platonic world of forms. Or something. Whatever it takes to convince you that it will work."
This seems really important to me because it gives me confidence in my ideas and desire to be a game developer, like I don't need to pass some special test in order to have a game idea and want to make it. It also intrinsically motivates me, it's sort of the feeling like "I'm given a block of marble, there is a man waiting to come out that I will uncover through my practice," which artistically feels really rewarding as a form of self expression. I don't know if this ideas is important to me just for a gamejam, but for long solo projects that I do more on my own, mainly because that mindset I believe could keep me motivated for a long while.
### so... what is your midterm game concept? (2-3 sentences maximum)
My midterm idea is me trying to emulate how it felt to practice the violin every morning as a child, then how it felt to play in school orchestra as a young teen, and then how it feels to practice now as a budding adult.
### what will happen in it? how big will your game world be? can you build all that?
It will be the player controlling "my" bow with their mouse, moving it up and down, and then my "father" or other vocal lines (in the next two phases it will be in my head) responding to their playing. They can react to these voices by pressing buttons on the keyboard to either rest or rebuke the voice in order to maintain their patience and stamina while playing. In the middle phase instead of a patience meter it's embarrassment, in the third phase it's a meditation meter. There isn't really a "win" or "lose" state, a norm in most of the games I make, it's mainly about getting to the end and letting the challenges happen to you, whether they are harrowing or not.
### what will be hard to make? foresee any difficulties? what do you need to learn to do?
The hardest part will be programming the bow movement, just because I struggle so much with expressing myself through code at times. Also, it will be a little difficult to find a VA that matches my dad's voice for the beginning voice lines.
## Devlog for 10/9/19
### What did you do last week?
I got the voice recordings of my "father" from my roommate, Alison Madden. I tried doing some coding stuff at the beginning of the week, like before last Monday, but I was pretty sick throughout the week and couldn't get that much done. I also made some final decisions about the core of my gameplay, like I am going to have only 1 level, I am going to have bow accuracy be more important in the game and have the "father" react to how accurate the placement of the bow is so I don't need to clamp the bow because I really enjoy the chaos of its movement when not clamped. I also think it would help lighten the mood of the game because my original idea was pretty sad it sort of bummed me out.
### What are you going to do next?
I'm going to get the audio reaction of the father working, with a whole random.range thing going on and such when the violin bow is out of the limits of the little 2-dimensional box I will make for it as a pro violiner myself.
### What do you need help with? are you going to code help desk or 3D art help desk?
I need help with textures and like applying them to models but I assume we are learning that in class tomorrow.
### How do you feel about your progress so far?
I'm okay, definitely having to cut out some stuff just for my own emotional sake and for the sake of time and other projects/classes/work. I do enjoy what I'm making, but it's a little more vulnerable than what I'm used to making for my usual games.

> ** ROBERT: ** I think navigating your personal boundaries, with what you're comfortable putting into your art, is a vital part of growing as an artist, so I'm glad you're reflecting on that. Also, I'm almost always a fan of scoping down, so good job with making that decision.

## Devlog for 10/15/2019
### What did you do last week?
I made the game finish-able from start to end. There is a start screen, there is an end screen. There are parameters for an end, but there isn't a difference between the "win" and "lose" state. Unsure if there should be a difference, I think if there is it should be an arcade type of game, where the end is always the same but you can get a better score the longer you last.
### What are you going to do next?
I'm going to make another meter, which is like "practice gained" and then a goal for the player to get, which is a certian amount of "practice gained." The problem with gaining practice is that you need to be touching the violin, and if you are the dad will be berating you. I also need to put all of the audio files in, but that's pretty easy because I'd just need to make more room in the random.range i stuff in the programming. I also need to make the "dad" asset and the "abby body" asset and then the "behind the arch" asset. I'm not completely sure if I want to have clips of myself playing the violin in there, maybe getting better as the levels progress?
### Do you need any help with anything? did you go to code help desk or 3D help desk?
I'm only having problems with UnityUI being buggy when built in WebGL, I'll probably go to one of my programmer friends for help.

## Devlog for 10/21/2019
### What is the difference between platform studies and critical code studies?
Platform studies: hardware based, tech based, OS based. Critical code studies: CS Philosophy, considers platform studies and the language something is written in, coding conventions, etc.
### In the “RND(1)” in 10PRINT, What does the “1” do?
The 1 is the seed that the random number will be returned for. It's like seeds with minecraft world generation.
### What does the 10PRINT result resemble? How would you use it for a game?
The 10PRINT result prints shit endlessly until it's told to stop, it's a neverending loop until something interrupts it. Not completely sure what this is, though, may need to go more in-depth.

## Devlog for 10/28/2019
### Which of the ports do you like most? What does the book say about it?
I like the Unicode Pearl port, just because it looks like a crazy maze like the original 10Print but more squashed together. For me, the lines connecting is really important, because then it gives the onlooker a meandering confused feeling of the original 10Print. The book says that instead of using / and \, it uses characters 9585 and 9586 to be printed because the contemporary slashes on that program don't fit the correct dimensions/aesthetics of the original 10Print, which I think is cool that we have power to manipulate and port in such a way where we can just make new characters to get what we want.
### What is an "esolang"? What's the point of an esolang?
An esolang is an "esoteric programming language." They are usually made for a purpose, either commentary on less "perverse" coding languages or to have a point with specific programs that are made from them.
### In this list of esolangs, which is your favorite / which is most interesting to you? Why?
I like ModiScript because the idea of making a language of quotes just from some famous politician is hilarious. Like because I'm not from India and don't know the impact of Modi's administration in any way, I'm sure I can't comprehend its entire impact, but I still appreciate it in concept: taking the quotes of some person and making it into a programming language.

## Devlog for 11/4/2019
### What type of prototype is example 2, and why?
Look & feel... the point is to get feedback from users and see if the object is the object feels promising or has potential to be "fun".
### What type of prototype is example 10, and why?
It's also a look and feel prototype, because by carrying the pizza box they can see how the laptop would feel when carried without having to actually make the laptop with the expensive parts. They can feel and see how it is in the person's hands for the size of the laptop. It's not a role prototype because the pizza box does not fulfill the role of the laptop.
## What kind of prototype are you making for the final project, and why?
Our game will be a look and feel prototype because it will not be filling the role of Doom which is already filled by Doom.

## Devlog for 11/11/2019
### How do you feel about the project?
I'm feeling good about the progress, I feel like we're all doing the different parts that we like and we all like this game enough for it not to be weird. I'm a little tired from my personal stuff but my teammates are competent and able to pick up in places where I'm tired. We've all done at least one system by now so that requirement is checked off!
### What are you supposed to do for this week?
I think I need to keep working on implementing UI with like the changing stats and such. I've pretty much taken up that task, which is cool because I'm starting to really get into doing UI for my personal projects. Maybe I can become a UI/UX gal and have infinite job opportunities. Hey Robert, if you know any AAA friends looking for a budding UI/UX intern please lmk. ;)
### What needs to happen next? what is most important to do?
We need to like block out the whole level so we can have people playtest running through it.

## Devlog for 11/18/2019
### How do you feel about the project?
I think it's going well. It's sort of at the back of my mind right now because I have so much to do for other classes, but I think my teammates have been really reliable and accommodating so far. I think the scope is way smaller than I was afraid it would have to be, given that I thought that we'd have to do every single portrait for the doom guy's face, but we don't. It just needs to look like somewhat okay.
### What are you supposed to do this week?
I told my teammates I can't do that much because I'm super busy with all my other things and studying for a Calc 2 placement exam, which really is a big amount of time commitment. I'm hoping to get one or two other sprites of the dude's face done. I got the basic prototype UI working with Frank last week but the graphics need to be updated, I'll probably do that in the upcoming weeks.
### What needs to happen next? What's important to do?
We're coming up to modeling and texturing, after that we need to tune the level design. I think right now art is paramount, Coop is handling sound. I'm a little unsure how to do 3d model texting which is stressing me out a bit but thankfully my group is letting me do the armor which should be easier to texture because the model is all green.

## Devlog for 11/28/2019
### What tasks did you complete over this past week?
I did the goal of the two of the Doom dude's faces and I also started on the model of the armor that's picked up.

### What are you aiming to do next?
My goal is to  emulate the soundtrack for the first level of Doom. This will probably take the rest of the time.

### How do you feel about the project
I'm definitely very sick of it. I would rather have an opportunity to make my own games. I tend to work best when I'm pushing my weaknesses in my game dev skills through my own creativity. Example, in Clara's class I struggle with 2d visual art and color, so I am trying to figure out how to really make my art work this way while my teammates handle other aspects. I also think I'm very good at ideas and game design and writing and this project has literally none of that, those things make it easier for me to get through making games. This project just makes me stressed and sad. Not that Doom sucks but like, once the stuff is programmed it's no fun because the assets are so boring to make.
### Did anything surprise you in the past week?
I really like 3d modeling and wish there were more 3d models in Doom. They're way more fun for me to do than 2d art.

## Devlog for 12/2/2019
### What tasks did you complete over this past week?
I started the music and I finished the model for the armor, but otherwise not much. The music is pretty good so far, though, I'm doing it on my phone. I'm pretty good at transposing and think I can get like basically what it is, although the instrumental sounds may be different.
### What are you aiming to do next? why?
I'm planning on doing the UI for the game, like doing the textures for it, which should be fine if I do it in the same style I did the guy's face in. I'm doing the "End screen" which will just be an end screen, not in the style of Doom except for maybe the same writing. Not the same art because I don't have time to copy the art. I'm also planning on finishing the music and trying to to the UV's for the armor, I may need help with remembering how to do that. I always need things repeated to me when I'm learning how to do them, but once I've got them solidified in my skill-set I can do them really well.
### How do you feel about progress on the project? has it been slow or fast? why or why not?
Feeling okay, I'm definitely not doing as well with it as I am my projects in my other classes, mainly b/c my ADHD gets in the way of stuff I'm not super passionate about. I'm glad I get to do a lot of interesting practice with it, though, which is always fun and good for my game dev tool kit. I think our progress as a group has been okay, we're a bit unorganized and there are so many things that need to be combined it's a little tricky to progress. We went really fast in the beginning when there were lots of things to choose to do and lots of things that were obvious to do but now it's a bit harder, dealing with the nitty gritty. Guess that saying that like "90% of the work happens after 90% of the process has passed" is true.

## Devlog for 12/9/2019
### What are you aiming to do next?
Like after this project? Just aiming to live my life, I guess. Keep on keeping on and game devving my personal stuff. But for this project I guess the final touches would be re-texturing the UI and expanding on the music.
### We are nearing the end... does the project feel finished? do you see the finish line in sight? why or why not?
I do see the finish line, there is very little left to do other than tweak things and polish up assets, which feels really good. I think we are definitely getting to a "finished" state, at least for the scope we gave ourselves: one level of Doom 1993.
### If you had to redo this project, what is one thing you would've done differently?
I think I would try to have the enemies be 3D models and sort of touch up that whole thing a bit more, just so there could be animations with them and so that they would look different depending on where the player is standing. I would hope I'd never have to redo this project just because I want to spend my time and energy working on my own things. I'd be willing to redo a commentary on Doom 1993 as this project but like... I am not passionate enough about this game to make it again. Maybe I'd ask my teammates to let me code more systems.