almost like any game engine or real-time system, a mode would work during stages.
those stages are even that called in particular times.

here is an example of Main function, actually this function is constructor of the main class.

```[cpp]
public Main()
{
    OnlyRaiseKeyEventsWhenInGame = true;

    Initialized += Main_Initialized;

    Uninitialize += Main_Uninitialize;

    Tick += Main_Tick;

    KeyDown += Main_KeyDown;

    ProcessAutomobile += Main_ProcessAutomobile;

    ProcessCamera += Main_ProcessCamera;

    ScriptCommandReceived += Main_ScriptCommandReceived;

    Drawing += Main_Drawing;

    OnFirstD3D9Frame += Main_OnFirstD3D9Frame;

    // Runs every 3 seconds (3000 milliseconds = 3 seconds)
    WaitTick += Main_WaitTick;

    WaitTickInterval = 3000;

    RAGE.OnWindowFocusChanged += CGame_OnWindowFocusChanged;
    RAGE.OnWndProcMessageReceived += RAGE_OnWndProcMessageReceived;
}
```


1.	**Initialized**: 
This event is raised when the script is initialized. It is subscribed to the Main_Initialized method in the Main class.<br>
when ever you want set variable, get data, or other things that must run before the script is running this is the place
2.	**Uninitialize**: This event is raised when the script is about to be uninitialized. It is subscribed to the Main_Uninitialize method in the Main class.
3.	**Tick**: This event is raised every frame update. It is subscribed to the Main_Tick method in the Main class.
4.	**KeyDown**: This event is raised when a key is pressed down. It is subscribed to the Main_KeyDown method in the Main class.
5.	**ProcessAutomobile**: This event is give you detail when you enter a vhiecle. It is subscribed to the Main_ProcessAutomobile method in the Main class.
6.	**ProcessCamera**: This event is raised when processing the camera. It is subscribed to the Main_ProcessCamera method in the Main class.
7.	**ScriptCommandReceived**: This event is raised when a script command is received. It is subscribed to the Main_ScriptCommandReceived method in the Main class.
8.	**Drawing**: This event is raised when drawing on the screen. It is subscribed to the Main_Drawing method in the Main class.
9.	**OnFirstD3D9Frame**: This event is raised when the first D3D9 frame is rendered. It is subscribed to the Main_OnFirstD3D9Frame method in the Main class.
10.	**WaitTick**: This event is raised at regular intervals defined by the WaitTickInterval property. It is subscribed to the Main_WaitTick method in the Main class.