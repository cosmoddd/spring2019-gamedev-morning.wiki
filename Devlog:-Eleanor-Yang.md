### Week 7-8_190401
#### Chapter 10 <br>
**-What is the difference between platform studies and critical code studies?**
Critical Code Studies: interpreting codes closely with the historical/social/humanistic context of its creation, reading it as something not only for the machine to function but also for a human to understand.
Platform Studies; interpreting codes as a specific application of a certain platform, focusing more on a lower computing level.

**-In the “RND(1)” in 10PRINT, What does the “1” do?**
1 specified a seed for the pseudorandom function. 
My guess: either the ID of a list of a pre-generated number or the starting position within a number.

**-What does the 10PRINT result resemble? How would you use it for a game?**
This specific line of code generates a maze-like pattern with two different characters "/" and "\" appears on a 50-50 possibility. This is very similar to the procedural path generator we did this week, which is also instantiating preset modules (prefab vs char) based on pseudorandom possibility. This kind of approach can be used for any type of simple random generation with preset units, from a single character to a complete game level. 


#### Chapter 25 <br>
**-Which of the ports do you like most? What does the book say about it?**


**-What is an "esolang"? What's the point of an esolang?**


**-In this list of esolangs, which is your favorite / which is most interesting to you? Why?**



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