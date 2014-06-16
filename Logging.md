####Tools
Logging in Unity is possible and very simple. If you know Java or C# there is practically nothing new. You can use the technique of the language you like. To remind all file methods as for Java and C# here is some documentation.
*  C#: http://msdn.microsoft.com/en-us/library/System.IO.File_methods%28v=vs.110%29.aspx
*  Java: http://docs.oracle.com/javase/7/docs/api/java/io/PrintWriter.html 

####Output format
Actually, it's possible to store information in any format or create our own according to our needs. Here is interesting article about [logging practices](http://dev.splunk.com/view/logging-best-practices/SP-CAAADP6). In conclusion, it depends only on our agreement and future needs.

####Example
The easiest way to log actions through the game is to create a new script. Inside the script implement a custom class that inherits from [ScriptableObject](http://docs.unity3d.com/ScriptReference/ScriptableObject.html) (a class you can derive from if you want to create objects That do not need to be attached to game objects).

```
public class Logger : ScriptableObject
{ 
   ...
}
```

In this class we can implement a variety of methods according to the events we want to log. Let's say a player starts a new game and we want to log this information and when it happened. To get information about time there's nothing easier than asigning our class a new property of type [DateTime](http://msdn.microsoft.com/en-us/library/system.datetime%28v=vs.110%29.aspx)

```
public class Logger : ScriptableObject
{
   DateTime time;

   ...
}
```

Now we can create a method that will log any info we want to textfile.

```
public class Logger : ScriptableObject
{
	DateTime time;

	public void NewGame()
	{
		time = DateTime.Now;
		System.IO.File.AppendAllText("logTest.txt", Convert.ToString(time) + ": new game started\r\n");
	}
}
```
With such class we can create instances in scripts where we want to log information and call appropriate methods at any situations.  