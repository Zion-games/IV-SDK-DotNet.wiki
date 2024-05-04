console window is the best way for debugging and check functionalities instantly.
here we will cover some of the features we have with the console window.

the Console class is in IVGame namespace.
so in order to call the functions below you need to call as follow:

`IVGame.Console.any_function()`

## **Properties**:

1.	`IsConsoleOpen`: A boolean property that indicates whether the console is open or not.

## Functions:

1.	`Open()`: A method that opens the console.
2.	`Close()`: A method that closes the console.
3.	`Clear()`: A method that clears the console.
4.	`Print(string str)`: A method that prints a string to the console.
5.	PrintDebug(string str): A method that prints a debug message to the console.
6.	PrintWarning(string str): A method that prints a warning message to the console.
7.	PrintError(string str): A method that prints an error message to the console.
8.	RegisterCommand(Script addFor, string name, Action<string[]> actionToExecute): A method that registers a command to the console.<br>
It takes a script, a name for the command, and an action to execute when the command is called.<br>
here is an example:
```
            IVGame.Console.RegisterCommand(this, "Test", 
                (string[] args) => { 
                    IVGame.Console.PrintWarning("Custom command 'Test' called!"); 
                });
```
9.	ExecuteCommand(string name): A method that executes a command in the console. It takes the name of the command to execute.
<br>
here is an example:

```[cpp]
            IVGame.Console.RegisterCommand(this, "Command1", 
                (string[] args) => { 
                    IVGame.Console.PrintWarning("this is command1"); 
                });
            IVGame.Console.RegisterCommand(this, "Command2", 
                (string[] args) => { 
                    IVGame.Console.PrintWarning("this is command2"); 
                    IVGame.Console.ExecuteCommand("Command1");
                });
```
when you will execute by writing command2 you will see that command 1 also was executed 