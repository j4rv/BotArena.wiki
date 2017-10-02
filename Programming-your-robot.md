# A robot class

## Properties

* **info**: It's a **RobotInfo** instance. It contains information about a robot's state at an specific turn:  
  * float health;
  * float energy;
  * float agility;
  * Vector3 position;
  * Vector3 rotation;
  * Vector3 gunRotation;
* **name**: The robot's name, it's currently used in some logs.  
* **order**: The last **Order** instance from this robot. You will use this property to add **Commands** that will be executed next turn.
* **enemies**: A set of **RobotInfo** instances. It contains all other robots's info.

## Virtual Functions

* **Think()**: This function gets called every turn.  
* **OnRobotDetected(RobotInfo robotInfo)**: This one gets called if your robot detects that it is aiming at another robot.  
* **OnWallHit(Collision wallCollision)**: This one gets called if your robot hits a wall.  
* **OnDeath(IRobot deadRobot)**: This one gets called if your robot dies.  

## Example

Here is a very basic robot:

```csharp
using BotArena;
using UnityEngine;

public class Searcher : ITank
{
	public Searcher() {
		name = "Searcher";
	}

	public override void Think() {
		order.AddCommand(Command.ROTATEGUN, 5);
	}

	public override void OnRobotDetected(RobotInfo robotInfo) {
		float power = Vector3.Distance(info.position, robotInfo.position) * 0.2f;
		order.AddCommand(Command.ROTATEGUN, 0);
		order.AddCommand(Command.ATTACK, power);
	}
}

```

As you can see, it sets its name in the empty constructor and it has a couple override functions: Think and OnRobotDetected.

**The 'order' property** contains a collection of **commands** that will be executed next **turn**.

The **Think** function will be executed every turn, so this tank will rotate his gun 5 degrees clockwise _every turn_.

The **OnRobotDetected** function will be executed if the robot detects that his gun is pointing to an enemy.  
* This tank will attack the detected robot with a power that varies depending on said robot's distance.  
* Adding the rotategun command with zero degrees will override the action added in the Think function, so this tank will not rotate next turn.