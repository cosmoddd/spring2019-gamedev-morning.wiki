Final Write-Ups
---------------------
**Code I wrote:**
 
public IEnumerator newScene(float MenuLoadPercent)
    {
        //MenuLoadPercent = (float)Random.Range(0.0f, 100.0f);

        if (gM.paperOrdered && !gM.paperReceived)
        {
            gM.paperReceived = true;
            SceneManager.LoadScene("Package");
        }else if (MenuLoadPercent < 30)
        {
            Startcoroutine("newScene"());
        }
        else if (MenuLoadPercent < 50)
        {
            SceneManager.LoadScene("Flip");
        }
        else if (MenuLoadPercent < 65)
        {
            SceneManager.LoadScene("Paper");
        }
        else if (MenuLoadPercent < 75)
        {
            if (!gM.phoneCall)
            {
                SceneManager.LoadScene("Phone");
            }
        }
        else if (MenuLoadPercent < 80)
        {
            SceneManager.LoadScene("Blue");   
        }else if (MenuLoadPercent < 90)
        {
            SceneManager.LoadScene("BlueHall");   
        }else
        {
            SceneManager.LoadScene("Hall");   
        }


        return null;
    }

Essentially, this is a menu loader randomizer. It begins with creating a random int between 1 and 100. There are several if statements which are essentially gates that load different scenes based on the random number loaded. This is set up the way it is for two purposes; firstly it means if we don't want a scene to be loaded twice, it is easily implemented, and secondly because we can finely tune the exact probability of each scene loading.

**Model:**



![](https://66.media.tumblr.com/7e4885e9023923431049b4bc01fc7c6b/tumblr_prd7k4E4RR1yn8x1no1_500.png)

cute right?

**System Explanation:**
Probably the most vital system of our game is also the simplest; four prefabs for almost anything we would need: Door open, door close, audio trigger and audio stay trigger. Door open and door close was simple scripts written by Kate and implemented by me, they would access a door hinge of a specific door and close or open it on trigger enter. They would then destroy themselves. The audio triggers work almost identically, instead simply changing the audio clip currently on the audio source child-ed to the player mover. The normal audio trigger would change once then destroy itself, whilst the stay trigger would have a timer counting up, triggering audio if the player stayed inside long enough. 

Essentially, whilst the trigger (which was the size of the room) detected an object with the player tag within it, a float would go up at the rate of 1*Time.deltaTime. Once this timer was greater than the first gate, it would play the first audio clip (set through a public audio clip) and then flip a bool as to not repeatedly play the same clip. If the player leaves the box, the timer is reset to zero but the bools are not so the player will have to wait through the same period of time without ever hearing the same audio twice. The timer caps are public so the same script could be reused over and over whilst we continually adjusted the timers for each instance.

Originally, these audio triggers worked by playing a one-shot, however, this lead to problems as we needed to interrupt the audio playing in certain situations or prevent the same clip from playing over and over in a cacophonous audio hellscape. The solution was to change this to a set audio clip to whatever and then play, less elegant in code but more useful overall. Then all I needed to do was position them throughout the level, set the correct audio clips, door frames and timer ints and we had a large portion of the game finished (This task was far more daunting than I realized, but we got there eventually.) Essentially, these prefabs are made for ease, they can even be seen within the scene view. There is no audio manager, just lots of tiny baby scripts repeated all accessing the same audio source.



Week (I don't know what week it is anymore)
---------------------
1. A task that was surprisingly easy was coding the "stay in room" triggers. I felt from the start that I knew how to approach the issue, and whilst there were a series of frustrating bugs from pure misclicks, it didn't take too long in the end. The same goes for "The Scope" endings, I had an idea and it worked perfectly. It took very little time to execute the idea, and only took 30 minutes or so of tinkering to make the rest of the world (i.e doors) to work along with the look.
2. The longest and most difficult task by FAR was walls. Oh my lord. Walls are extremely problematic as they constantly form gaps, collide with other objects and so on. I have spent 50% of my time fixing issues as they arise. Thought it is too late for this project, from now on I intend to begin the process with plugins and a process that'll automatically fix these tiny issues that rip you from the world. This task is still not done, it probably never will be.
3. I think our initial problem was simply scope. We intended to do the boss's office and far more 3D modeling than we have. However, thankfully, the entire group seemed to come to the consensus that this was not feasible and our production process (that is, starting with the office) meant that this was thankfully a non-issue. I had to write some new endings and make some new rooms (which was my main goal this week), but beyond that, it wasn't too catastrophic. I find it's always best to start with what is 1000% required and treat everything else as a stretch goal. This has allowed us to have a lot of fun without having to completely rework the project based on our order of operations. 

Week 11 Homework
---------------------
1. Emotionally I struggle to feel motivated on this assignment. This is for three reasons. Firstly, this is not my baby, I saw someone else's baby and am now recreating it from paper mache and bits of tape. Whilst I understand the point of the exercise, I feel like I'm attempting to recreate a shred of the Monalisa using crayons. Secondly, the Stanley Parable has very few design problems. The majority of the programming is well within my understanding and I'm just sort of motoring along. There's no drive to solve something, it's just a mountain of menial tasks. Lastly, I don't think this will function as a very effective portfolio piece, as it involves not much prowess or creativity. This means the main reason I'm working on this is for its own sake, so the project has just devolved into a soul-sapping slog. That all being said, I don't think this assignment is pointless, I just wish there was more room for play and experimentation.
**Even games that are boundlessly and wholly autonomous creative works require a large helping of 'creative tedium' to get them finished.  That's just part of the bargain w/ game dev.  Periods of raw creative freedom collide with granular technical workouts from dullsville.  The key to this assignment is realizing this and knowing how to pace yourself when the next big assignment comes your way.**
2. The only major issue that has cropped up thus far is door work. Doors rotated in certain ways would refuse to open and close. This was mainly solved through a bucket load of booleans and communication. Kate had the door scripts whilst I had the doors in a scene so we just had to maintain a continuous line of back and forth until the issue was isolated and Kate could solve it. 

Week 10 Homework
---------------------
1. After the code Passover, I feel we're all on the right path. There were no major coding concerns and most of our errors are simply small typo's. The only concern is a singleton script Kate is working on that may be too ambitious in what it's attempting. However, Kate feels confident and in the worst case scenario I have an idea of a simpler solution we can employ. 
2. I think the team is communicating extremely well and dividing up work very efficiently. I'm slowly implementing each element into the main scene and essentially filling the gaps with smaller scripts that are easy to write but necessary and in that regard, I think I'm contributing greatly to the team. Everyone seems to be very clear on their objectives overall and what is expected of them at the end of the week. The team works as intended, I just hope we're all working hard enough for the deadline. Additionally, everything has been a prefab from the outset, which is a choice I made that I think has been extremely helpful for everyone. Materials, hitboxes and so on can be easily changed across the project, even rooms are set up as prefabs so they can be moved about easily. 
3. I worry that the way I'm structuring the unity project is incorrect. As in, the way I am literally managing walls through simply using prefabs and sort of sticking them together the best I can. I don't know if this is the right way of approaching things and if it's going to create issues for the team later. I'm trying to make it look nice simply by repeatedly returning to each wall and adjusting it slightly. But I honestly just don't know if this is the right way of doing it. This issue is extremely boring but I worry it'll create larger workloads in the future. 

Week 9 Homework
---------------------
1. I have to say, I'm very concerned about this assignment. The problem is unlike some other projects this one seems exceedingly easy until it isn't. And it's impossible to know at what point it will cease to be simple but I can see it coming and I'm not quite how to prepare for that. For example the level generation and getting the audio lines perfect will certainly be colossal tasks, however, we just aren't there yet. Basically, things are smooth sailing as it but soon that won't be the case and I can't work out what I can do now to stop that from happening. 
2. This week I'm mainly working on compiling. Adding triggers where they're supposed to be, setting up prefabs and organizing game objects. It's mainly just busy work that somebody has to do so it's not all too difficult. The thing I constantly fret over is whether or not I should be tinkering with other's codes and if me moving this or deleting that will ruin the git. 

PART 2:
1. The greatest failings of DarkLands seem to be scope and vision. Whilst the project was genius in its ambition, it tried too much too soon, achieving none of its goals when completed. Real-time combat along with RPG elements plus a randomly generated narrative would be incredibly ambitious for a modern AAA development team, let alone one back then. Additionally, the management was wrong from the start, sure there were communication issues and the "hands-off" management style was damaging at the end, but I think vision was the route of the issue. People did not know what they were making and so if you want to run a "hands-off" management style you need to at least start everyone off on the same page and facilitate communication between teams. In this case, it wasn't even an issue of people veering from the path with their own vision, there wasn't truly a vision to start, just an idea to do a lot of stuff that hadn't been done before. 
2. I would absolutely 100% cut the bloody randomly generated narrative. It never works. Ever. Quests that take place in random locations with random goals are at worst buggy and overlap in ugly ways and at best exceedingly shallow. Perhaps one day AI can generate more human dialogue and engaging quests than we ever could, but we simply aren't there yet. I would certainly keep the central drive of the game: A medieval game based on perception. I would focus my team on system design, priests, alchemy and the like. Character creation sits on the edge for me because it can be very interesting and contribute a great deal to any CRPG but it also threatens to be time consuming and meaningless.

Week 8 Homework
---------------------
1. Example two is primarily a look and feel prototype as it's designed to explore how a user would interact with a specific object. It doesn't take into account the greater role of the application or how it would be executed within a greater program, instead, it purely focuses on making a singular interaction easy and intuitive. 
2. The tenth example is somewhere between feel and role as it is designed to explore the user experience of a laptop within a certain context. It takes no consideration of the actual materials or testing any true systems, but it begins to answer questions towards what feel they should strive for and what role this architects computer should fulfill for its consumers.
3. I think for our final project we are creating a prototype somewhere between look and feel, and an implementation prototype as it is a functional system design to replicate the look and feel of a pre-existing game. I wouldn't say it's integrated as it doesn't take great consideration on its role. The role is instead pre-determined. This project's role is a homework assignment and so we don't need to explore the necessity or complexities of our games context. However, the feel and the systems that convey this feel are something we need to delve deeply into.

Week 7 Homework
----------------------
1. Platform studies specifically regards coding and programming on a computational level and considers more technical aspects such as hardware and operating systems. On the other hand, critical code studies looks at code in a similar way some look at a bible: a text open for interpretation, and a representation of the culture and beliefs of the time. Platform studies offer a method through which critical code studies can further investigate.
2. The 1 after RND is very similar to the way we use random.range, it sets the range of the random number pulled from the seed to a value between 0 and 1. So it RND(1) is very similar to Random.Range(0,1) or even Random.Range.value. 
3. 10Print is essentially a maze generator but represents optimized procedural generation which is useful in an infinite number of ways. For example, even a simple dungeon generator could be based on the 10Print code. 

PART 2:
1. I found the JavaScript/Perl port to be particularly interesting as a graphic designer. Specifically how the kerning and stroke weight of slashes and backslashes can completely disrupt the port of a single line of code. I found it really interesting how a simple graphic design choice can have such dramatic ripple effects, especially in an ASCII setting.
2. Esolang refers to esoteric programming languages such as pika where the only inputs are pika, pikachu and pi. Whilst there is no functional use of these languages, they serve a purpose when treated as a text rather than a tool. They experiment with computational functionality and allow for expressive programming under unique conditions. 
3. I think rockstar may not be my favorite but is extremely interesting. It's a programming language that tries to form 1980s rock ballad lyrics through the code you write. Firstly this emphasizes the exercise of treating code as text rather than functional writing, but furthermore it almost leans into the DaDaist movement and creates art that is nonsensical yet still valuable. 


Week 6 Homework
----------------------
https://polycount.com/discussion/41232/lowpoly-sub-1000-triangle-models I found this discussion about low poly art incredibly interesting. Specifically the rigged grim fandango post. I believe he created it through placing a front on and side on image into his modeling software and then tracing. However, even with this simple technique, he was able to perfectly recreate the grim reaper using less than 400 triangles. Interestingly most of these triangles were in the hands, however, I believe this was for rigging and animation purposes. I found it incredible that such a well-designed character could be boiled down to something I could achieve in an afternoon. 

This realization in congruence with constant critiques to "simplify" and "lean into the aesthetic" on other posts, demonstrated to me that the best 3D modeling occurred out of software. It's an issue of design, not time or limitations and so I shouldn't feel held back by merely being a beginner modeler because I'm an experienced designer.

Week 5 Homework
----------------------
1. I feel wearing more hats than ever is a concept that resonates with me quite well. The more games I work on the more I jump from a writer to a character artist, to a UI/UX designer. It's almost hard to specialize from all the jobs I constantly and jumping between but it's also been teaching me how useful a versatile developer can be. 
2. Last week mainly focused on the conveyor belt functionality and beginning level design and 3D character modeling. My game is starting to take shape but there's still some slight mechanic tweaking required.
3. The next step is implementing my models and getting a level functioning. Not so much as a space but as a series of instructions and designing what the player will have to do to "beat" the game.
4. I'm happy with my progress. I feel I'm constantly wrestling with 3D assets but I'm surprised with how well this game has come along. I just get an extreme amount of stress whenever starting the next step because I can never tell if it'll take 5 minutes or 5 days. 

Week 4 HomeWork
----------------------
1. I actually found his second step to be the most helpful and for an unusual reason. The average game jammer tends to go too big and makes something way out of scope for the project. I have the opposite problem and often don't believe something is feasible even when I'm assured it is. I need to believe that a game is a reality and possible when I go into it and then reduce the scope if needed, rather than underselling me and my team from the start. 
2. My game project is called Airport Anarchy. It's a silly game about waiting for your bag after a day-long flight and the feeling of being hit by a wall of luggage that isn't yours. The game starts off simple and boring, letting the player explore the space and slowly reaches insanely chaotic. 
3. The main thing in the game is the random spawning and increasing rate of bags coming from the conveyor belt. The space will be small so I can actually make it look good but the player will hopefully be able to explore a little bit. 
4. The two hardest parts of my game are the conveyor belt and the grab mechanic. Both of which aren't essential to the games functionings so I've set them as stretch goals. However, I feel they would really make the game feel alive and more than just a midterm project, they're just extremely difficult things to execute with my skill. 

Week 3 HomeWork
----------------------
1. He has to create renders to actually see the object as a surface in 3D studio. In modern-day programs such as Blender the surface is constantly rendering previews and materials can be shown simply by switching render modes so it's much easier to see what the object looks like in physical space. 
2. 3D studio has a lot of the traditional functions such as transform, translate, create object, scale and normals editing. It also works with the selection process of faces, corners and edges. Surprisingly, it has some more useful complex functions such as the smooth function to smooth curvatures. 
3. 3DSR4 came out in 1994 along with Cruisn' USA the racing game for the N64 and DOOM2. However, the most common and popular games of the era were 2D games, likely due to the incredible difficulty in producing 3D assets that looked passable. 
4. I would definitely prefer to be working in today's 3D modeling. Though it would be nice to be working back when games were an emerging medium, I struggle with 3D modeling and the more intuitive user-friendly systems allow me to at least attempt 3D mockups, which would be impossible years ago. 

Week 2 HomeWork
----------------------
1. We use triangles rather than quads because it is the minimum number of points required to unambiguously define a plane. It is exact whilst preserving processing power.
2.  Z-Buffering and the painter's algorithm are both methods of managing occulsion. The painter's algorithm sorts polygons from closest to furthest, then painting the furthest first and the closer polygons sequentially like a painter. However, a faster method than this is to simply work down the polygons as they are listed rather than sorting them. To ensure the correct polygons are still shown and hidden a Z-buffer is used. Essentially, every pixel is set to a Z value of infinity, then whichever pixel has the lowest Z value wins the bidding and is the pixel shown. Obvious every pixel will be lower than infinity to start but it also means the polygons closest to the player are the pixels shown whilst further polygons are hidden due to a higher z value. 
3. The normal of the table in front of me would be pointing straight up as the table is a flat surface therefore directly up is perpendicular. Therefore the normal of the table in front of me as code would be as follows Table.transform.position + new Vector3(0,1,0);
4. I've literally seen the issue of Z-fighting a million billion times but never recognized exactly what the problem was. When she explained it was an issue of hierarchy and fighting over being the rendered pixel it was a huge aha moment that explained so many glitches. 
-----------------------
Week 1 HomeWork
-----------------------
For me, either the role of a writer or designer/system designer would be a dream job within the industry. Whilst I don't take any particular pleasure in programming the mechanics of a door opening, I take immense joy in developing a holistic visual and practical system of doors that communicate information in a method so subtle that player isn't even aware it's happening. I like systems I can see and touch and though I understand it is often believed that designers are a superfluous part of a team with more concrete skills such as art or programming, I think a good designer (game designer or otherwise) is often the invisible difference between a fantastic game and one that completely falls apart. I would like to exist in the space that makes that difference. Then again, because of my love for literature and film, I can't help but love the prospect of writing for games, developing entire worlds around doors, understanding their society and mahogany based religions. In a sense this is still design, except you design without restrictions, using words rather than visuals to communicate the systems you have designed. **This sounds a bit like theatre-of-the-mind, or the foundations for a tabletop RPG session.**

My hell would be something along the lines of a network designer, although they are integral to making a lot of games functional, they seem so far detached from the creative process and only work towards a right answer: an online system that functions smoothly.  Even programmers get to tinker with juice and feel but network programmers literally only work to integrating the system into an international scale. **The Souls games, proving an exception once again, somehow integrated the network systems of those games into the creative process of the Souls world-building, as well as gameplay.** They certainly aren't unnecessary but it would be the last place I'd like to end up.  **Everyone I know who has added networking as part of their game has had their hair turn grey because if it.  I'd say only do it if the people involved reaaaaly want it.**