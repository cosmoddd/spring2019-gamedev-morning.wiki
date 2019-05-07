### Week13_190507
 _I know this is pretty late... But I managed to fix a major bug with our code!_

**- talk about one task you completed, and how long it took -- it probably took longer than you predicted... why?
was anything surprisingly difficult or tricky?**

I finally made our Mario be able to slide constantly off along the slide, as well as controllable with scripts to turn its direction, with animation playing. I was actually pretty frustrated to find out how long it took to make a good icy level, while my first couple of bad movement examples in earlier projects are about that icy feeling. It is way harder than I thought to make something controllable even if it seems pretty similar to the effect I achieved with simple Rigidbody, and now we are using a completely new method to just make it slightly more controllable. 

**- talk about a mistake you made or a misunderstanding you had about the project... when did you realize it, and how did you resolve it?**

Probably underestimated how much the slide level will take? But once it's done, we are in a good position, since most of the animation and sound FX is done, and the textureing for the level isn't too hard. I am glad we have another week to finalize everything.

---

### Week12_190430
**- emotionally, how do you feel about the project right now? are you depressed? worried? optimistic? excited?... and why do you feel that way?**

I am actually a little concerned about our group since the movement script has not made much progress over the last week. Partially because although I have set up the Cinemachine and trigger system very early in the process, my team members are not familiar with that system, and cooperating camera move using scripts and plugins takes time. I am pretty confident that I'll get my character model and animation part done soon since I have the rig ready, and I have the run cycle (the most important animation) done and imported, but I am worried about the level models since no one has started it. I am going to bring it up during the lab session and probably try to have some sort of draft implemented by the end of the lab session. 

**- talk about one specific problem that happened with the project, and how the group fixed it**

One problem that we had and are still having is that we have very different habits of programming, and working on the same script using different methods is time-consuming both for implementing and for debugging. We are using more comments now and that significantly helped us understand each other's code. 



---

### Week 11_190423
**- how did code review go? did you learn / realize anything about any part of your project, or workflow?**

The core code of our group is quite complete functional-wise. We haven't start actually building the level, but we basically have all the parts that we need to build up the gameplay. I feel like we are in good progress if we can finish all functional code by this weekend and start working on modeling and visuals.

**- talk about one thing you are doing well**

I am pretty happy with my Mario model. I have re-topologized the entire mesh, uv mapped and textured the hat, and finished cutting seams for the rest of the mesh. I went through some tutorials as a recap for rigging and skin binding. I am planning to work on the rig first and texture it later.

**- talk about one thing you need to improve; how are you going to improve at it?**

I should have started re-topology right away after I finished sculpting, instead of trusting Zbrush's auto ZRemesh and realizing it totally messed up my intended edges for uv seams.  


---

### Week 10_190416
**- other than the giant Git mess this week, how else are you feeling?**

I kept working on the Cinemachine system over the weekend to achieve a smooth transition for most of the cameras. I fixed the issue where the player sometimes would walk towards the camera instead of walking forward. Also, I spend some time making my models as well.


**- what are you working on this week? is there anything you don't know how to do?**

Keep working on modeling and animation. I'll try to remember how to do rigging for skin weight painting.



**- Where did Darklands fall apart at the development level?**

The over-complexity of systems, lack of communications, and over-ambition for scope. MicroProse was too optimistic about the project that they were not familiar with, and they were too pushy for complex systems and simulations. The character-generation system, real-time combat system, procedural narrative, and alchemical crafting all overlap upon one another arbitrarily, without smoothly blending together. Also, it seems like the development team does not have a clear vision about the game they were making during the design process, neither did they know what kinds of experience they wanted to emphasize and let the players perceive. There is clearly some communication and scoping issue within the team.


**- If you were in charge of Darklands' development team, what would you cut from its design? What would you keep? And why?**

I would first cut off the procedural narrative and replaced it with a handcrafted storyline. Since Darklands want to achieve in-depth simulation via complex systems, it is crucial for its narrative to control the pace that player encounter these new systems. Also, doing hand design narrative could help incredibly with balancing problems, and probably saving some times for the project to be actually finished.



---


### Week 9_190408
**- what type of prototype is example 2, and why? what type of prototype is example 10, and why?**

Both Example 2 and 10 are Look and Feel type of prototype since the two cases both focused on demonstrating intended user experience. For Example 2, the 3D interface is not built for the target platform, therefore does not exemplify the actual technical solution. Instead, it functions as a visual representation of intended user interaction experience. The purpose of this prototype is to show how users are going to interact with the design, which makes it a Look and Feel prototype. Similarly, for Example 10, the pizza box is used to test out how the architect is feeling when holding a pizza box size and weight object ---  the intended size and weight of the computer, which is also part of the user experience that Look and Feel prototypes focused on.


**- what kind of prototype are you making for the final project, and why?**

Our current stage is making a combination of look and feel prototype and implementation prototype. We are making test build for player control (to see if player feels confortable and intuitive when using the control), and how our desired movement could be realized in Unity, our target platform.


---

### Week 7-8_190401
#### Chapter 10 <br>
**-What is the difference between platform studies and critical code studies?**
Critical Code Studies: interpreting codes closely with the historical/social/humanistic context of its creation, reading it as something not only for the machine to function but also for a human to understand.
Platform Studies; interpreting codes as a specific application of a certain platform, focusing more on a lower computing level.

**-In the “RND(1)” in 10PRINT, What does the “1” do?**
A parameter for RND function, so that a random number between 0 and this parameter is generated.

**-What does the 10PRINT result resemble? How would you use it for a game?**
This specific line of code generates a maze-like pattern with two different characters "/" and "\" appears on a 50-50 possibility. This is very similar to the procedural path generator we did this week, which is also instantiating preset modules (prefab vs char) based on pseudorandom possibility. This kind of approach can be used for any type of simple random generation with preset units, from a single character to a complete game level. 


#### Chapter 25 <br>
**-Which of the ports do you like most? What does the book say about it?**
I like the outcome generated by Perl and JavaScript with Unicode because of how faithful the visual is, but I found the PATH port far more interesting, even though it does not look like a port anymore. As the book says, this kind of language is not designed to understand, but to confuse and amuse.

**-What is an "esolang"? What's the point of an esolang?**
An "esolang" is a type of scripting language that is not designed to maximize functionality but to express certain aesthetic values. If we consider normal programming language as classic art, esolang is the equivalent or contemporary and post-contemporary art that make critical commentary on the existed ones.

**-In this list of esolangs, which is your favorite / which is most interesting to you? Why?**
Piet is the most interesting for me since it complete differentiate code-reading experience of human from machines. when looking at the sample code, I cannot have a single clue about what it is, yet I still enjoy how the color and geometry displayed. For me, I really appreciate how Piet reminds me that art can carry information and logic, and it's an interesting attempt for machine to read such kind of coloful pieces.

---

### Week 6_190309
**- The Thread I like: [[WIP] [UE4] [Environment] Overgrown Abandoned Hospital](https://polycount.com/discussion/187583/wip-ue4-environment-overgrown-abandoned-hospital)**

**- What kind of 3D asset did they make? What techniques did they use to make it?**

The artist I refer to (Andrew M Kelley) is making an environment asset. His creating process involves multiple techniques ranging from blockout, modeling, UV mapping, to lighting and surfacing(texture creation, texturing etc.)


**- What kind of feedback are they getting? What was the most important feedback?**

The feedback he got is really positive because his work is truly amazing. Among all the advice he received, I think the most important one is for the size of his door. Someone in the comment mentioned that the size of his door seems a bit off compared to other assets in the scene, and suggested him to use real-world dimension for assets so that they look more realistic and proportional. He took the idea and use the number that the comment suggests.

Another thing I noticed that he did from the beginning and relevant to this topic is that he has a basic human model placed in the scene. I don't know if it's just for render purposes, but I feel like having a player-sized model in the scene when creating is another helpful tip to keep things proportionally correct.

**I really like Andrew Kelley's use of annotation in his screenshots.  It's a good way to shorthand ideas for future implementation.**


---

### Week 5_190305
**- which of those 10 things resonates with you? why?**

"I still can’t estimate tasks" and "I still have further aspirations" resonates with me the most.
I often overestimate the time I am able to work (concentratedly) every day and my luck of not run into any stupid bugs. Also, I find it sometimes very hard to concentrate on what I initially wanted to do. For this project especially, I keep having new exciting ideas coming up. It turned out that about 50% of my time was spent on trying (and later trashing) these ideas. Therefore by the end of the day when I actually look at my project, I only saw shifts in direction but not very much progress towards finishing, which is very frustrating.


**- what did you do last week?**

I added a new mechanics into the game which could let me shrink down the size of the world, tuned the movement script (not changing much after trying a bunch of stuff), and sketched out the second (out of 3) part of the game on paper.  

**- what are you going to do next? do you have any concerns?**

Finishing the second part, and playtesting a lot to assure playability. I am going to make a simpler RG machine for the second part of the game which could be fun but challenging. I am a little worried about the third part since I haven't got a concrete idea yet, but I think even if I don't have it, the game is still kind of complete with the first two sections.

**- how do you feel about your progress so far?**

It's Okay. Not exactly what I want it to be but I am positively anticipating the outcome. I am a littlebit behind the schedule I set for myself but I don't worry too much of finishing it. I just hope I can catch up soon to save up time for final tuning and juicing. 



---

### Week 4_190225
**- which of Michael Brough's steps seem most important to you? why?**

For me, the most important step is 7, tying all hanging threads together with something simple. I always appreciate the workflow of finishing something first and building upon the existing project, rather than going for too great a scope and not finishing anything. For most of the time, there's a simpler substitute for my original idea, which is not only easier for me to develop within a short period of time, but also (in most case) easier for players to comprehend.


**- so... what is your midterm game concept? (2-3 sentences maximum)**
An fps combining with treasure hunt (resource collection). Player's sight is gradually blurring without finding new contact lenses in the map.

**- what will happen in it? how big will your game world be? can you build all that?**
not big, I am thinking about procedurally generating the level so that there would be variations each time the player plays. I am going to start with primitives and see if I have time to replace them after the mechanics are done.


**- what will be hard to make? foresee any difficulties? what do you need to learn to do?**
For now, I don't foresee anything beyond my capability, but things happen.

---

### Week 3_190219
**- Why do you think the user make renders at 2:22 and 3:18? Why do you think we don’t regularly make renders when working in Blender today?**

2:22 is to check silhouette, and 3:18 is to make sure that the lighting is in the right position. Nowadays 3D software has many real-time rendered features that give us enough perspective and texture to preview the outcome.

**- Which functions / buttons from 3DS 4 are in Blender too? Name at least 3 similarities.**

I was using Maya all the time, but I believe Blender and Maya share most fuctions. 
Some Functions I noticed:
 <br> - Create Curve/Line
 <br> - Move Vertices
 <br> - Revolve
 <br> - Ortho view
 <br> - Smoothing
 <br> - Create Lightsource
 <br> - Assign Materials/Shader


**- What year is 3DS 4 from? Google / name two 3D games from that year.**

1994
Doom II (1994)
Final Fantasy VI (1994)

**- Do you wish you were alive making 3D back then, or are you thankful you are learning 3D in 2018?**

Definitely in 2018(2019). Although I am always overwhelmed by the volume of content of 3D software I've used, I know that there's very likely an easier way to do certain things as long as I do research. And 3D software nowadays saves so much time for artists on repetitive process, so that people can create more stunning work.


---

### Week 2_190212
**- Why do we rely on triangles instead of quads (squares) in 3D graphics?**

Because triangles have three vertices, which are the minimum points required to define a plane. Quads can either potentially define no plane, or take extra calculation power. 

**- What’s the difference between the Painter’s Algorithm vs Z-Buffer?**

For the Painter's Algorithm, the computer will first arrange all polygons in order from far to near, and then fill out all pixels of each polygon. Therefore, some pixels might be filled twice under this approach. However, for Z-Buffer, the computer does not need the sorting process. Instead, it will compare and determine the closest distance of each pixel and fill it with the corresponding color. In this case, each pixel is only filled once.

**- Look at a physical surface near you. What is it? If it were in a video game, what is its surface normal in Vector3? Why?**

A desk surface in video games will have a surface normal of Vector3 (0, 1, 0), pointing upwards. Because it's horizontal, and its rendered/visible surface is on the top of the mesh. Therefore its surface normal should be pointing outside of the mesh, which is upward in this case. 

**- Pick a part of the video where you thought either "wow that makes so much sense" or "wtf is that, why would you do that?"**

I am wondering why does Z-Buffer pick ∞ as the starting point and gradually move inwards instead of doing a ray-casting from the display as we do in Unity. 


---

### Week 1_190204
- Which industry role(s) sound the best and/or worst to you?

I prefer Art Director the most and hate Monetization Designer the most. My preference on Art Director comes from my art background. For me, this position seems to be a good balance between art and game design, for this person need to have an in-depth understanding about the game (how it works, what kinds of gameplay it’s going for etc.) and concept art. I appreciate this kind of work because what initially attracted me about games is largely game arts. And after learning more about game arts and creating some by myself, I now believe that great game artworks need to cooperate closely with gameplay. 

For Monetization Design, I am just bad at economics and accounting in general.

**You're probably not as bad as you think, and getting your head around this aspect of the business will empower you in all manner of ways.**

- Which role(s) was surprising, boring, easy, hard, cheap, expensive, superfluous, essential 

Surprising: Legal    **probably the most important of them all, imho**<br>
Boring: QA Tester   **tedious, but oddly meditative if you're in the right mindset**<br>
Easy: Community Manager   **easy...until the community gets out of hand.**<br>
Hard: Systems Designer   **agreed**<br>
Cheap: Localization    **surprisingly expensive**<br>
Expensive: Tools Programmer  **appropriately expensive** <br>
Superfluous: Player <br>           
Essential: Player            **I see what you did there...**<br>  


---