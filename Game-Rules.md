## Match

A Match consists of a number of rounds.  
At the start of every round, all players will get its robot instantiated on a random position with a random rotation (always upside down).

After a certain turn (500 by default), all alive robots will start taking damage over time. This is done to prevent infinite rounds.

## Turns

Every turn, each robot will execute the commands that the AI added to the *order* property.

### Turn time

A turn happens every certain time, which is equal to **Fixed Timestep * TimestepsPerTurn**.  
By default, Fixed Timestep is 0.0166 and TimestepsPerTurn is 2, which means that a turn happens every 0.0332 seconds or 30 times a minute.

If a robot was not able to calculate its order on time, it will get a **penalty of 5 damage** (by default).

## Points

Right now, the only way to obtain points is by **winning**.  
Winning means that your bot is the last bot alive. A draw can happen if two bots die on the same turn.  

A **victory** grants you 100 points.  
A **draw** grants 50 points to each of the last alive robots.