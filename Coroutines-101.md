Pros:

- operates in linear time, so that makes it…
- great for timed events & sequences
- great for controlling spread of functionality over time
- clears up your Update() function of timed loops and nested conditional statements.  
- flexible use of time, can wait per frame, til end of frame, til end of time 
- can feed it any values, just like a function, basically just runs like a function in controlled linear time
- can run functions (and other coroutines) inside it

Cons:

- Developing more complex co-routines may require debugging to follow its logic.  Debugging can be like trying to solve a nasty mystery - and risks interrupting the flow of development.
- Calling CoRoutines inside the Update() function is risky unless you know what you’re doing. To avoid freezeing Unity, HANDLE WITH CARE

Recommended Uses (for the scope of this assignment):  

- Cutscenes
- Time-Specific Events
- Scripts that do a LOT of things at once (use a CoRoutine to spread those things out).
- Sequences
- Animations
- Timers 

# Coding example:

<using System.Collections;
using System.Collections.Generic;
using UnityEngine;

**// no need for an Update() function in this script - we're using Coroutines!**

public class CoroutineTest2 : MonoBehaviour
{
        Rigidbody thisRigidbody;
        public float thisForce = 5;

    void Start()
    {
       thisRigidbody  = GetComponent<Rigidbody>(); ** //get the rigidbody of the object**

       StartCoroutine(CountDownLaunch());**  // initialize the coRoutine you want to start.**
    }

    IEnumerator CountDownLaunch()        **   // always declare CoRoutines using IEnumerator**
    {
        print("Countdown timer in 5...");

        yield return new WaitForSeconds(1f);  ** // always use 'yield return' to split up the Coroutine instructions.**

        print("4...");

        yield return new WaitForSeconds(1f);

        print("3...");

        yield return new WaitForSeconds(1f);

        print("2...");

        yield return new WaitForSeconds(1f);        

        print("1...");

        yield return new WaitForSeconds(1f);    

        thisRigidbody.AddForce(Vector3.up * thisForce, ForceMode.Impulse);
     **  // after the coundown, you add the force!**
    }

    IEnumerator SlowLoop()
    {
        for (int i = 0; i < 10; i ++)
        {
            print("We go through the sloooooow loop.  We're currently at... " + i);
            yield return new WaitForSeconds(1f);
        }

    }

}
> 