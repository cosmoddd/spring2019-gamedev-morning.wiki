
### 5/6/2019
**DEVLOG 13 - _final project check in_**
>talk about one task you completed, and how long it took -- it probably took longer than you predicted... why?

Creating the hole seemed surprisingly easy at first; after a bit of research, it became clear that cutting a hole in meshes wouldn't be ideal and that instead using shaders and physics layers to fake it would be better. The movement was also pretty simple initially - just a basic transform.position. However, after testing things out and realizing the full functionality needed for the hole, it became abundantly apparent that although our manner of faking it did make things easier in some manners, it made movement more complicated than we initially expected. In order to collide with things, for example, we had to recode the entire movement system and add another physics layer for hole collisions in order to set up certain boundaries.
>was anything surprisingly difficult or tricky?

Again, the movement was surprisingly difficult, but the issues we had with colliders were probably the most surprisingly complicated. We'd assumed it would be a pretty simple trigger script, but that ended up being rather convoluted. 
>talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?

A misunderstanding we had was about how we would go about texturing the project. I'd assumed it would be some kind of special lighting effect, and we started working on that for a while. I read tutorials on Unity's lighting system, looked up interviews with Esposito, etc. I only realized when we talked to Francesca that lighting effects are more typically controlled by shaders and the vast amount you can do with them.
***
### 4/30/2019
**DEVLOG 12 - _project check in_**
>emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?

I'm optimistic, but a little stressed. We've got most of the central mechanics together, but modeling is a lot, and we haven't been doing as much of it as needed; models like the castle and main characters have taken longer than anticipated. I think we'll get it done on time, though, I'm just going to feel a little worried until we get done with it. 
>talk about one specific problem that happened with the project, and how the group fixed it

We're having trouble with some of the triggers; the water and catapult mechanics wouldn't always trigger the triggers we need or if they did, the physics wouldn't work this way. We fine tuned our collider and triggers to get them to work more reliably, and moved away from using the physics system and into a more scripted movement set - it allows us to control the objects a lot more carefully.  **good idea.  fine-tuning physics can be a huge rabbit hole and a lot of games fake it when necessary.**
***
### 4/23/2019
**DEVLOG 11 - _project check in_**
>How did code review go? Did you learn / realize anything about any part of your project, or workflow?

Code review went well; everyone was on track and was getting things done. Models are getting done at a good pace, no new scripts (or rather, no functional new scripts) had been made, so there wasn't much else to look at other than implementation of new shading techniques, a polishing of the movement, and some minor bug fixes (ie. having raycasting the hole to a point ignore objects that weren't the ground).
>Talk about one thing you are doing well.

I think I'm doing a well at realizing the mechanics of the original game and getting a similar overall fee, as well as trying out new techniques to make assets; ie. I tried making a sound effect for when the hole grew.
>Talk about one thing you need to improve; how are you going to improve at it?

I need to work more on my skills in terms of developing as a team. I forget to comment code often, I sometimes start working on things in my scenes without letting other people know, and I forget that to check in with my team often. I'm going to improve at it by trying to be more communicative from now on.
***
### 4/16/2019
**DEVLOG 10 - _project reflections & darklands_**
>Other than the giant Git mess this week, how else are you feeling?

I'm feeling pretty good about our project. We've been making good progress, and though we still don't have all the mechanics implemented, a lot of the core stuff is there. Our hole works, the catapults launches things out, you can move the hole around. We're all getting a lot of work done and at a good pace.
>What are you working on this week? is there anything you don't know how to do?

This week I've been working on getting our start menu working, helping out a little with the mouse movement of the hole, and fixing bugs. I worked a little on learning how to get the lighting right and started implementing the water launcher as well.

>Where did Darklands fall apart at the development level?

From the very beginning there was a lack of communication and coordination amongst the developers. There was an intense lack of planning; the developers seemed to be trying to improvise their way through most of the game, a lead programmer was not made aware of the entire scope of the game or even what it was at its core, and they went over budget time and time again.
>If you were in charge of Darklands' development team, what would you cut from its design? What would you keep? And why?

I would keep the generated world, scale down the character creation, and cut the complicated menus of locations and streamline that. The number of passages a system like that creates weighs down the development incredibly, and often leads to just worse writing in general. The generated world is really an interesting and unusual manner of creating a world for this style of game, and could really stand out if worked on further. The character creation is a really fun concept, but I think for practicality's sake should be at least, in part, scaled down. A lengthy character creation process can weigh down a game immensely.
***
### 4/9/2019
**DEVLOG 9 - _what do prototypes prototype_**
> What type of prototype is example 2, and why?

Example 2 is a look and feel prototype. It was made to see whether the look and feel of a feature, in this case the handle box interface, was a good idea. It models both the final look of the design decision as well as how it would feel - ie. you can get a feel for how the final handle box would behave as you drag it the box around the room, and you can clearly see how it would look in a final version.
>  What type of prototype is example 10, and why? what kind of prototype are you making for the final project, and why?:

Example 10 is a look and feel prototype, albeit an early and rough iteration of one. This is because designers were testing out how a portable computer would feel to carry around as well as look using a weight pizza box.

For our final project, we're making an integration prototype. Our game is supposed to be as close to the real game as possible, not only modeling the implementation of the game mechanics and code, but also the look and feel of the original game and the intended role of the game as well. We're not exploring a specific aspect of the game, but rather recreating it and ensuring our game is a complete design on its own.
***
### 4/1/2019
**DEVLOG 7 - _10PRINT ch 10: introduction_**
> What is the difference between platform studies and critical code studies?

Critical Code Studies is the interpretation and critical analyzation of computer source code. It's an exploration of source code in terms of all contexts and involves, though is not limited to, a careful reading and analysis of the code itself.

Platform studies is more concentrated on the concrete side of things; it has more of a focus on the technology - virtual machines, hardware, etc - that runs code to interpret technology and society.
> In the “RND(1)” in 10PRINT, What does the “1” do?

The 1 is the argument passed through the RND function. It dictates that the RND function will return a semirandom value between 0 and 1 using the current seed - which, if invoked before any other instance of RND will be the same across every Commodore 64.
> What does the 10PRINT result resemble? How would you use it for a game?

The 10PRINT result resembles a maze. Moreover, it is a procedurally generated maze. One could use it to make a map for a game, in a similar, if a bit visually simpler, fashion to the projects we've been working on.

**DEVLOG 8 - _10PRINT chapter 25: ports to other platforms**
> Which of the ports do you like most? What does the book say about it?

My favorite port of 10 PRINT is the Unicode Perl. According to the book, in Perl there's the necessity of having a double backslash (\\) as the \ is used to create special characters (ie. \n inserts a newline). Moreover, the Unicode characters are similare to the PETSCHII characters, and are adjacent, which creates a nice visual feel.
> What is an "esolang"? What's the point of an esolang?

An esolang, or "esoteric language", is an unusual programming language, which is made to explore an atypical region of programming language design or create a commentary.
> In this list of esolangs, which is your favorite / which is most interesting to you? Why?

The most interesting one to me is Piet, as it makes its code look like abstract paintings. I actually looked up some examples of code in Piet, and its truly fascinating how someone came up with a coding language that is entirely visual. It doesn't seem too useful - I cannot imagine having to debug some code in Piet, but it definitely makes you think about things in a rather different way.
***
### 3/11/2019
**DEVLOG 6 - _3d art showcase critiques_**
[Here's the thread.](https://polycount.com/discussion/208295/ue4-wip-sword-shrine)
> What kind of 3D asset did they make? What techniques did they use to make it?

The 3D asset made was a pack of modular components for medieval ruins. They 3DS Max for the base meshes, and then sculpted the assets further with ZBrush. They also used masks to give moss a more natural texture. They'd set up the assets in Unreal Engine 4 to create a sort of game environment.
>What kind of feedback are they getting? What was the most important feedback?

They received feedback on varying textures (so that there was more variety and visual interest than just strictly gray, rock textures). They also received advice on how to implement and accurately position some moss they were considering adding. I think the most important feedback was on having a variety of textures to keep the scene visually interesting.
***
### 3/4/2019
**DEVLOG 5 - _things learned by keeping a devlog_**
> Which of those 10 things resonates with you? Why?

The thing that resonates with me the most from the reading is the concept of using it to schedule time better. As a chronic procrastinator, having a devlog pushes me to make sure that I regularly have clear progress done with whatever I'm working on. I'd feel terrible if I wrote a devlog and there had just been no development, so if I need to write a devlog, I have a tendency to try and make more tangible progress for the sake of having actual content.
> Midterm Devlog:

The first week I'd created a general movement system using a tank controller, polished up the bus's movement, and started implementing other cars, so over the course of the last week I worked on getting the other cars' movement working smoothly - cars won't hit other cars, they stop when hit three times, they'll go flying a little if hit by the bus - as well as implemented a timer and got started on 3D modeling the car and bus models. I worked a little on changing the map (introduced an exit and finished up a method of randomly generating traffic) as well.

I still need to finish up the map and make sure the timer and implemented version of it work effectively. I'm not concerned about it, but it's just a lot of work to be done. I think my progress is fine; the things in game are pretty simple, and I have it planned out, I just need to get through it all.
***
### 2/25/2019
**DEVLOG 4 - _how to do a game jam_**
> Which of Michael Brough's steps seem most important to you? Why?

Tying everything together (step 7) is incredibly important to me because it's what really makes a game seem cohesive and thus like a real game and not just a project or game jam game. It's the loose ends that I tend to be most critical of when I have a project I've done for school or something like it, and making sure everything just is wrapped up, even if it's in a way that doesn't make total sense or is a sort of hack of a better way of doing things can make the game feel so much better.
>What is your midterm game concept? (2-3 sentences maximum)

My midterm concept is a game about driving through traffic with a bus, but in the idealistic way of getting through it to your destination (maybe exit off the highway) through any means necessary - plowing into other cars, going off-road, all of it would be fair game.
>What will happen in it? How big will your game world be? Can you build all that?

You'll drive around a bus, using a tank controller, through a highway with other (slow) moving vehicles. The bus will be able to push over other vehicles and break through, but the ultimate goal of the game is to get to your exit before the timer ends. The game world will just be one stretch of highway, so I think I could definitely build all of it.
>What will be hard to make? Any foreseeable difficulties? What do you need to learn to do?

The hardest things to do would probably be fine-tuning the movement system, making sure the other vehicles' movement patterns are appropriate (ie, they stay in the lanes and move slowly, use signals, etc), and creating a system for managing and tracking damage done to vehicles and parts of the map.
***
### 2/18/2019
**DEVLOG 3 - _3DS 4_**
> Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Blender today?

The user probably wanted to see and get a feel for what the object would look like when rendered. The work space only shows the the breakdown of the shape via its cross cuts, so it would be hard to tell if what you were making would look correct when rendered without rendering it to test. We don't need to regularly make renders when working in Blender because Blender's space has the object previewed with a spotlight, so there's no need to render as regularly it to check how it looks.
> Which functions / buttons from 3DS 4 are in Blender too? Name at least 3 similarities.

The 'Group' and 'Auto-smooth' are both in Blender and in 3DS 4. There's also the shape mesh tools, like Cube and Sphere, in both.
> What year is 3DS 4 from? Google / name two 3D games from that year.

The 3DS 4 came out in 1994. Two 3D games from that year were _The Need For Speed_ and _Doom II_.
> Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?

I'm glad I'm learning 3D now. Though it certainly looks like the 3DS 4 was certainly not a piece of bad software, and was actually surprisingly intuitive from my perspective, I think that technological advancements in how powerful a piece of software can be just make learning 3D modeling now so much easier. 
***
### 2/11/2019
**DEVLOG 2 - _3D Graphics_**
> Why do we rely on triangles instead of quads (squares) in 3D graphics?

Three points in a 3D space define only one plane, whereas a quad could have more than one plane in it. Having only one plane makes it a nice simple building block, and additionally, you can always use triangles to make a quad.
> What’s the difference between Painter’s Algorithm vs Z-Buffer?

The Painter's Algorithm organizes all the polygons in a scene from farthest to nearest, and then renders it in that order.
Z-Buffering doesn't sort the polygons, but instead tracks the distance of every pixel in the scene by checking the distance of all the polygons, individually, overriding a pixel's distance with a smaller one. 
> Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?
My floor, if it were in a game, would have a surface normal of (0, 1, 0) as it is pointing upwards.

> Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"

It never occurred to me that the textures or fill would be applied via just line by line checking pixels and then filling the polygon with them. In hindsight it makes so much sense, but it's interesting to understand that a lot of our work in 3D modeling comes down to a lot of building 3D shapes out of 2D shapes and fills.
***
### 2/4/2019
**DEVLOG 1 - _THE DOOR PROBLEM_**
> Which industry role(s) sound the best and/or worst to you?

Creative Director, Designer, Writer, Gameplay Programmer, UI Designer, and Level Designer sound like the best roles to me. I love the overall conception of games, so a job like creative director would be a dream, but I also love setting up games on a smaller scale, so things like designer, level designer, or gameplay programmer are also really interesting. They set up vital parts of the experience for players. Following that, writing has always been one of my favorite things to do and in terms of video games that would be an ideal job, even if it is simply writing a line of dialogue for a small interaction like opening a door. Finally, I like to dabble in graphic design so UI designer would be a pretty interesting role as well. 

The role that sounds the worst to me, however, is Core Engine Programmer. I would simply be incredibly bored or frustrated by their jobs. Core engine programmers need to manage the basic systems and optimize code, which sounds exhausting to me.

> Which role(s) was surprising, boring, easy, hard, cheap, expensive, superfluous, essential ____?

Monetization Designer was a surprising role. While I don't typically enjoy games that monetize further than necessary, I think a decent monetization designer who knows what they're doing could figure out a way to monetize a game without detracting from the experience, so it's interesting to learn that it's a role that people have in the industry.

***

**The mobile studio DOTS in NYC is ALL about that monetization design.  -G**  

