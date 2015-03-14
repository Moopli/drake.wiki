# Who's On First?

The problem is a simple one: We have a bunch of objects, each doing actions. Different actions take different amounts of time. Each object should do its next action as soon as the previous is complete. The problem is, how?

# The Solution

Let's create a queue; which contains the objects which need to move, and thus represents the order in which objects will be updated. So, say we pop an object off of the queue -- it does its action; but now what? We have to put it back in the queue, otherwise it shan't move again. So, we decide to shove it back in the queue. But wait -- where do we shove it back in? We could shove it back in at the end of the queue. That would work, but then we wouldn't have any actions taking more or less time. So, let's say our action takes 3 time. So, we bump our object back three slots; so three time later, it'll move. "But wait!" you'll say, "that wont work!". And you're right. That won't work -- what happens to the objects in fourth? They never get a chance to move.

As it turns out, there is an easy way to fix all of this. Let's say we have a priority queue PQ. PQ is a priority queue of queues. Each queue is a queue of objects. Anyways, each element in PQ contains a bunch of objects which will move a certain time in the future (how far in the future being the index). So, here's our algorithm:
* Pop first queue in PQ, call it Q.
* Iterate through all objects O in Q:
  * Let O pick an action -- moving through map, attacking, etc
  * O does the action
  * The action takes a certain amount of time to complete -- insert O in the queue this far back in PQ. (No zero-turn actions here)
* Push a new empty queue onto PQ.
* GOTO step 1.

## Implementation details
PQ can be handled as a rotating queue -- a circular linked list,  with a moving pointer to the start of the list -- hence, the first step of popping and the last step of pushing are foregone for simply repointing to the next queue. This works, because our active queue, once we've handled all objects in it, will be empty. So when we rotate the circle, the empty queue will end up at the end of the list.
