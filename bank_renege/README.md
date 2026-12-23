# Bank Renege

Covers:

- Resources: Resource
- Condition events

A counter with a random service time and customers who renege. This example models a bank customer and customers arriving at random times. Each customer has certain patience. They wait to get to the counter until they have reached the end of this patience, from there they will abandon the queue, thus, reneging their place in the line. New customers are created by the `source` process every few time steps.

---

Being the first simpy script I have gone through the part that jumps out at me is the generator-centric methodology that determines the event creation. In this case, when a customer comes and how long they stay in the bank for. This is also were `yield` comes in as a way to hold on to the generator until "it generates".

In this case, the event type shown here is a `timeout`, where events are processed after a certain amount of simulated time has passed.
