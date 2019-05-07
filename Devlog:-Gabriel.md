### WEEK 13 homework, due May 7th (last HW assignment of class)
#### *talk about one task you completed, and how long it took -- it probably took longer than you predicted... why?*
Scripting the player controller and getting it to work properly took surprisingly long for how complicated (or uncomplicated, rather) the code was. The main hurdle was just incorporating everybody's changes as they came and making sure it all worked together.
#### *was anything surprisingly difficult or tricky?*
Coding the UI was somewhat of a challenge until I gave up on trying to have variable aspect ratios and accepted the game will run at 1200x800. A good decision, in my mind.
#### *talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?*
The main issue I had with this project is fairly minor, and revolved around the organization of the groups files in the unity project. We didn't do a good job of labeling our work to make it clear what the purpose of a script was or what scenes were important to keep. I ended up taking 30 minutes during class to finally organize everything and place them into sensible nested folders.

***

### ***WEEK 12 homework, due April 30rd***
#### **emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?**
I'm feeling like things are going pretty well. We have all the core systems designed like the UI, the pickups, the movement, the gunplay, ammo tracking, player control, etc. The only major thing left to do now is the modeling and artwork for the levels and designing the environments themselves, and my teammates have been doing amazing work on that front. I'm not worried all about this project going into the last leg of the semester.
#### **talk about one specific problem that happened with the project, and how the group fixed it**
We had a bit of an organizational issue with our unity project last week. We had created a folder for people to put their test scenes, but then everyone began making their own folders for their test scenes to store the assets and scripts that they were playing around with in them. I made copy's of scripts to develop in my test scene to make sure that I didn't mess with anyone else's stuff, and that ended up being somewhat confusing for my teammates. I took a couple hours last week though alongside the group to organize all the content into different folders, figure out what we didn't need to keep around, and set things up nicely. 

***

### ***WEEK 11 homework, due April 23rd***
#### **how did code review go? did you learn / realize anything about any part of your project, or workflow?**
Honestly I feel like we're on a pretty good track. The last big hurdle is designing the levels and making sure the enemy AI works properly inside it, but I trust Parker to do a great job with that. I feel like our workflow may not have been the most efficient in terms of broad organization, but we did a good job breaking the project down into manageable tasks and distributing those across the group.
#### **talk about one thing you are doing well**
Scripting. Our scripts are on point and I feel really good about how clean, organized, and functional it all is.
#### **talk about one thing you need to improve; how are you going to improve at it?**
Modeling and artwork isn't developed yet so... we need to develop it.

***

### ***Devlog pt. 1: reflect on your project, ~100 words***
#### **1) other than the giant Git mess this week, how else are you feeling?**
I'm feeling like our group is ahead of the curve. We've managed to complete a lot of the core systems for Doom such as the UI, pickups, basic movement, and enemy AI. There are still some big hurdles ahead, getting the enemy AI to work nicely with the maps and levels, working out projectiles, and etc. but I feel like we're in a good place. 

#### **2) what are you working on this week? is there anything you don't know how to do?**
This week I'm going to work on spreading out some of my scripts so that they're more specialized and clean. I'm also going to work out the projectiles script and design my obligatory model for the game.

### ***Read this article on Microprose's Ill-Fated [Darklands](https://www.filfre.net/2019/03/darklands/)***
#### **3) Where did Darklands fall apart at the development level?** 
"It was plagued by poor communication and outright confusion from beginning to end, as Arnold Hendrick and his colleagues improvised like mad in the process of making a game that was like nothing any of them had ever tried to make before." This is a pretty succinct explanation of everything wrong with the design. Their hands off approach simply didn't work with a game of this scope.
#### **4) If you were in charge of Darklands' development team, what would you cut from its design?   What would you keep?  And why?**
Honestly I don't know where to start. This is possibly the most bloated design I've seen in a game from this era. It's a bit hard to answer this question without first-hand experience with the game, since I have to take this reviewers word for the merits of different systems. The "generative narrative" seems interesting, but it needs a much tighter design surrounding it.

***

### ***Comments on a 3d modeling thread***
Link: https://polycount.com/discussion/208295/ue4-wip-sword-shrine

This is an entire room's worth of models rendered in UE4 that looks absolutely fantastic. The visuals are inspired by japanese shrines, with a sword upon the pedestal. The creator designed it all in UE4 with an emphasis on proper lighting. 

One of the most interesting suggestions was to carve out the writing in the sign over the shrine through modeling, rather than applying the flat text texture over it, giving it a more authentic feel with depth. Another poster linked various images of japanese homes and shrines to give the OC advice on the design, for example advising the sword to be placed closer to the ground. Other suggestions included adding imperfections to the wood, incense with spiraling fumes into the air, and lovely curtains that stream from the walls. It's really incredible seeing how the room's design evolved over time.

To give you an idea of this transformation without scrolling through the entire thread...
#### [Original Upload](https://us.v-cdn.net/5021068/uploads/editor/7c/faanzzf8djir.png)
#### [End Result](https://us.v-cdn.net/5021068/uploads/editor/r5/6hlp4ggwoc4r.png)

**It's a great thread, and Annamaria also highlighted this post.  It's great when you get to learn a bit about the cultural details of this sort of space alongside all the dazzling technique of high-level gfx design.**

### ***Autobiographical Game Devlog***
I've made good progress in improving the presentation of the game; I'm lucky in that I pretty quickly figured out the core gameplay loop for the game and the movement system for it, so I'm spending most of my time on superficial stuff such as audio and lighting. I still have a lot of work to do, but I think i've finished with a lot of the major assets, such as the stage. Audio is easily the biggest challenge still ahead of me, and I think I'm going to have to just settle for low quality self-recorded audio, which I think will be better than just having text pop up on screen. 

**Sounds great!**

***

### **which of those 10 things resonates with you? why?**
"It feels like I'm trending in the right direction" and "I have a better idea of my progress" both resonate with my strongly as someone who often gets overwhelmed and struggles to approach big assignments. Being able to document the work I've completed and see in clear terms what I've accomplished makes it much easier to see where I'm going and feel better about myself, in general. It's the same reason I got into the habit of journaling. 

### **write a 100-150 word devlog entry about your midterm project**
Last week I put together the basic framework of the game using simple 3d objects in unity: A stage, the screens surrounding the stage, the audience stands, and the bubble where the actual gameplay takes place. The game mechanically functions as it did in the original prototype, but I've added a ticking time clock (although that's not playable yet). The main thing I feel like I need to work on now is getting the audio design correct. I've switched the design I came up with last week with something more "game-show" like, with an announcer and a jeering audience and so on. To that end, I need to create and implement a variety of sound effects, at least:
* Audience Cheering
* Audience Booing
* Audience Gasping
* Audience Clapping
* Announcer Introducing the game, and the basic rules

I'm not sure yet if I want to record a whole bunch of dialogue for this yet and figure out how to implement it in unity. I think I might try to. I also need to develop a couple of major assets for the game.
* The Stage
* The Audience Stands
* The Podium
* The Staircase
* The Table

**We're covering audio next week, btw.**

***

### **which of Michael Brough's steps seem most important to you? why?**
"Start with the smallest thing that the player does regularly in the game. If they're mostly moving a character around, then that. The core interaction. Code it." 
This may just be me, but I really struggle with breaking down large or imposing tasks into something approachable, so having this so plainly stated like this is really empowering. I can see how people get caught up on all the larger details of the world without ever really broaching development.

**There are days when I open Unity and I'm like 'I can't even...' but then I look at my Trello board and it totally brings me back to my center me.  Breaking down big tasks into manageable chunks is absolutely essential in this practice.**

### **so... what is your midterm game concept? (2-3 sentences maximum)**
The idea I had was a game that sort of focuses on the struggles I have with anxiety, and methods of dealing with it. The game world is a cage, and the challenges faced are bigger-than-life representations of struggles I and other people go through. The challenges are mostly puzzle and narrative based: for example, a pill sorting minigame that gets more difficult each time the character gets a new prescription, or a 

### **what will happen in it? how big will your game world be? can you build all that?**
Players will explore a series of chambers or perhaps islands in what appears to be a dead or dormant section of a person's mind. Each area is locked up with a specific anxiety or insecurity, and players must untangle them head on to improve the health of the brain while learning more about the characters. The scale of this could be pretty big, but I think I'm going to limit it to 3 chambers **(I was just going to suggest 3 chambers.)**, at the most. I don't think I will have a problem with writing dialogue or implementing dialogue in Unity, but designing two or three different puzzles could be difficult. 

### **what will be hard to make? foresee any difficulties? what do you need to learn to do?**
I'm not super talented at art, so I will probably go with a minimal visual style, a sea of darkness within which these "islands" of anxiety appear, floating in nothingness; flickering lights and shadows. I think the biggest element of this game I need to learn for is audio design; I'm not proficient in audio design software or how to effectively work with it in unity, but I think that this concept screams out for a claustrophobic sound design; muffled breathing, buzzling, the creaking of wood, etc.

**Good proposal!**

***

### **Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Blender today?**

Because there was a pretty significant process going on. Renders has a pretty nasty lag where it takes a lot of time between making the changes and seeing the changes. I can't imagine how much longer development must've taken back in ye olden days with this software, but I guess it evened out with the quality of models they were tasked to produce.

### **Which functions / buttons from 3DS 4 are in Blender too? Name at least 3 similarities.**

Bevel, Lighting, and Extrude are all still present. 

### **What year is 3DS 4 from? Google / name two 3D games from that year.**

1994. Donkey Kong Country had 3D rendered graphics, as did the Tekken game released that year, I believe.

### **Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?**

No, god no. Please no. This looks absolutely awful and I deeply appreciate the conveniences of Blender and other 3d modeling software like Maya.

***

### **Why do we rely on triangles instead of quads (squares) in 3D graphics?**
Triangles are efficient as with just 3 points, a plane can be drawn through them. It is the simplest form of a plane, and the simpler the mesh, the easier it is for the computer to render. 

### **What’s the difference between Painter’s Algorithm vs Z-Buffer?**
The Painter's Algorithm works from the background to the foreground. It determines the distance of each polygon and then fills them individually. 

Z-Buffer doesn't sort polygons and is more efficient as a result. 

### **Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?**
The surface normal of an object is a vector that is perpendicular to an object's face, so for the wall to the right of me (a plane), it would be a straight line going left.

### ** Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**
Anti-aliasing, to be honest. It was always a term I was familiar with but never really understood until having watched this video. 


***

The essence of the Door problem to me is that game development features complicated elements of both design and production; that for every decision you make you need to not only consider the design ramifications of it and how it fits into the larger design of the game but also the practical and logistical concerns associated with the "Door". Game development is incredibly complex and multi-faceted and keeping both sight of the bigger picture and the smaller details is a challenge. 

Looking over all the ways that different workers in the game industry interact through the Door problem is interesting, and is a succinct way of demonstrating the different roles they serve. 

I feel I have the most interest in how the door problem through the context of Level Design and Writing; although I know that Game Writing is a thankless job.  **(Depends on who's thanking you... or not)**  Level design interests me because I feel it encompasses the broad concepts of player experience while other jobs focus on bringing that level into reality. I also enjoy contextualizing players actions through clever writing. The worst roles I see here are mostly administrative, as I spent enough time stage-managing to be sick of micromanaging others. **Consider: What if they were actually good at their jobs?  Amazing, even?  How would you feel about managing an amazing, on-point team?**

It's hard to say how important all of these different roles are, but I have no doubt that they all exist in different respects during the course of game development, even if they do not actually have their own job title. Something I hadn't considered was the Tools Programmer, whose entire job is to make the jobs of the other designers easier. **Easier while they're around.  Harder once they go away and their contract expires and you've gotta work with the tools they made for you, without a safety net.**  I don't think I've ever heard of a UX / Usability Researcher before. **UX is 'user experience'.  Quality-of-life stuff.  The feel of Mario's jump.  The navigability of a menu screen.  Apple basically built their business on UX.  Usability Researcher is just a fancy name for someone who is obsessed w that stuff.  UX is buzzy in mobile, but most good games have great UX, as a matter of due dilligence.**
