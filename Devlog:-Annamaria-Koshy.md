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

