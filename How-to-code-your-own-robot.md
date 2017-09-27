## CSharp and IDE

BotArena bots are programmed in **C#** and compiled into a **dll** file that BotArena will load to instantiate your robot.

You will need an IDE to build your bot, this tutorial will focus on [Microsoft Visual Studio](https://www.visualstudio.com/), but any other IDE should be able to get the job done.  
If you are not familiar with Visual Studio, [this page](https://msdn.microsoft.com/en-gb/library/ms173064(v=vs.90).aspx) could be useful for you.

## First steps with Microsoft Visual Studio

1.0 Download the installer from [here](https://www.visualstudio.com/), when you open it, it will ask what components you want to install. Select the ones in this image ******IMAGE******. After it has finished installing, launch Visual Studio.

2.0 Now, inside Visual Studio, we'll create a new project; click **File -> New -> Project**  
2.1 Select the Class Library template. On the left: **Templates -> Visual C# -> Windows Classic Desktop -> Class Library**  
2.2 Change the *Name* and *Solution name* of your project.  

3.0 Now, let's download and add the BotArena and UnityEngine libraries. [They are located here](https://github.com/J4RV/BotArena/tree/libraries/Libraries).  
3.1 At the right of Visual Studio there should be a windows called *Solution Explorer*. **Right click in *References* and click *Add Reference...***  
3.2 If you want to move the libraries to another folder, now it's the time to do it.  
3.3 Click the browse button and add both libraries. Ensure that their checkboxes are ticked and click OK.  

4.0 Create a new class and make it extend an implementable robot (ITank for example).  
4.1 The next steps about programming your robot will be explained with an example...

5.0 When you are done building your robot AI, click **Build -> Build Solution**. This will compile your project into a *dll* file, its location is shown in the *Output* window.  
5.1 Move your dll into the **Libraries** folder in BotArena.  
5.2 Check the *How to configure BotArena* page to add your bot to a Match.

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

