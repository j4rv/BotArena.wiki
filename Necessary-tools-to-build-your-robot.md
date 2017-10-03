## 🔨 CSharp and IDE

**BotArena** bots are programmed in **C#** and compiled into a **dll** file that BotArena will load to instantiate your robot. 

You will need an IDE to build your bot, this tutorial will focus on [Xamarin Studio](https://www.xamarin.com/platform) (named MonoDevelop for Linux), but any other IDE should be able to get the job done.

## 🏁 First steps with Xamarin Studio

1.0 Download the installer from [here](http://www.monodevelop.com/download/). Install its requirements and Xamarin Studio.  
2.0 Open Xamarin Studio.  
3.0 Click on **File -> New Solution... -> .NET -> Library (C#) -> Next**.  
3.1 Introduce your project and solution names.  
4.0 Now, let's download and add the BotArena and UnityEngine libraries. [They are located here](https://github.com/J4RV/BotArena/tree/libraries/Libraries).  
5.0 In your Xamarin project, right click **References** and click **Edit References**  
5.1 Click on the **.Net Assembly** tab, and then click on the **Browse** button. Add the libraries downloaded at point 4.  
5.2 Make sure that the checkboxes on both libraries are ticked ☑.  
6.0 Create a new class (or use the default MyClass) and make it extend an implementable robot (ITank for example).  
7.0 [Time to implement your bot!](https://github.com/J4RV/BotArena/wiki/Programming-your-robot)

## 🔨 Compiling your bot

1.0 When you are done building your robot AI, click **Build -> Build (your_project_name)**. This will compile your project into a *dll* file.  
2.0 Clicking the **Errors button** will display the Error Pad which contains the **Build Output**, your dll's location should be there.  
3.0 Move your dll into the **Libraries** folder in BotArena.  
4.0 Check the *How to configure BotArena* page to add your bot to a Match.  
5.0 Run the executable and watch those robots ~~murder each other~~ fight!  