# Quick Start Guides
This topic provides brief user material to enable users to get started quickly on a variety of topics.
## Creating New Graphics Applications
Covers the basic steps to create a graphics-enabled application from scratch, starting with a blank MPLAB project and finishing with a graphics application equivalent to aria_quickstart.
### Description
This tutorial provides information on how to create a new touch input-enabled graphics project using the MPLAB Harmony
Graphics Composer (MHGC). The following hardware setups are supported:
* SAM E70 Xplained Ultra board (DM320113) with High-Performance 4.3" WQVGA Display Module with maXTouch
(AC320005-4) Display (Plus ICD4 In-Circuit Debugger (dv164045), ICD4/PICKit Adapter Board (ac102015))

**Getting Started**
Before beginning this tutorial, ensure that the MPLAB X IDE is installed and necessary language tools as described in Getting Started With MPLAB Harmony. In addition, ensure that the MPLAB Harmony framework is installed on a local hard drive and that the correct version of MHC plug-in is installed within the MPLAB X IDE.
Follow the tutorial found in MPLAB Harmony Core Library Help > Creating Your First Project to first learn about the basics of software development using MPLAB Harmony. Successfully completing the tutorial can serve as a confirmation of the software setup.

**Configuring the Hardware**
**SAM E70 Xplained Ultra board with 4.3” WQVGA Display**
There are two programming options. The primary option is the Micro B Embedded Debugger (EDBG) port. Power to the board can also be supplied via this connection. The secondary option is via the ICD4 debugger with the ICD4/PICKit 4 Target Adapter Board (Power has to be provided from power supply in this alternative setup). The image below shows both the EDBG and the ICD4 connection options:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Setup.png)
 
Configuring the 4.3” WQVGA Display requires disconnecting the ribbon cable that connects the display to the interposer board.

![Microchip Technology](images/QSG%2060%20Seconds%20Bottom%of%20WQVGA%20Display.png)

First, release the ribbon cable from the interposer board. Next, release the black clamp on the E70’s J2 connector and turn the display over. Finally, insert the ribbon cable into J2 and close the clamp.

![Microchip Technology](images/QSG%2060%20Seconds%20Connecting%20Ribbon%20Cable.png)

The board and display are powered by a Micro B – USB A cable from PC to the “Debug USB” port on the E70 board. The ICD4 Debugger and ICD4/PICKit4 Adapter Board are connected as shown above.
**Tutorial Steps**
1. Launch the MPLAB X IDE. From the File pull-down menu, select New Project. (This will bring up the New Project dialog window.)


![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project.png)

2. On the New Project dialog window, be sure the project type is 32-bit MPLAB Harmony Project, then hit the Next > button.

![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project%20Choose%20Project.png)

3. In the New Project dialog window, fill in or select the information needed as follows:
• Harmony Path - be sure it is pointing to the MPLAB Harmony framework installation.
• Project Name - Type in MyProject or some other name.
• For the SAM E70 Xplained Ultra board, select the ATSAME70Q21B as the target device.
The New Project dialog should show the following:

![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project%20Name%20and%20Loc.png)

Select Finish when done.
4. In the MPLAB Harmony Launcher dialog window select the Launch Path that corresponds to the Harmony installation to be used. In the example below, both MPLAB X IDE’s default configuration and the project’s path point to the same MPLAB Harmony installation:

![Microchip Technology](images/QSG%2060%20Seconds%20Harmony%20Launcher%20Example.png)

The select the Launch button. When the “Configuration Database Setup” dialog window appears, just select Launch:

![Microchip Technology](images/QSG%2060%20Seconds%20Config%20Database%20Setup.png)

MHC’s component graph should show:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Project%20Graph.png)

5. In the MHC’s Available Components panel drag and drop the SAM E70 Xplained Ultra BSP onto the project’s Component
Graph

![Microchip Technology](images/QSG%2060%20Seconds%20Chose%20BSP.png)

6. Next drag the Aria Graphics w/ PDA TM4301B Display graphics template onto the project graph:

![Microchip Technology](images/QSG%2060%20Seconds%20Choose%20Graphics%20Template.png)

Then answer Yes to all the dialogs that follow. The Project Graph should show:

![Microchip Technology](images/QSG%2060%20Seconds%20Initial%20Project%20Graph.png)

After rearranging the components:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Project%20Graph.png)

7. Launch the Graphics Composer from the MHC Tools Menu:

![Microchip Technology](images/QSG%2060%20Seconds%20Launch%20MHGC.png)

Next, the MHGC’s Welcome Dialog should appear. Click the first icon to create a new graphics design.

![Microchip Technology](images/QSG%2060%20Seconds%20MHGC%20Welcome%20Dialog.png)

If the Welcome Dialog does not appear, it is because it had been disabled previously. In the MPLAB Harmony Graphics Composer (MHGC) screen use the left-most icon to create a new graphics design.

![Microchip Technology](images/QSG%2060%20Seconds%20Create%20New%20Design.png)

NOTE: The Welcome Dialog can be re-enabled by using MHGC’s File > Settings > General menu:

![Microchip Technology](images/QSG%2060%20Seconds%20Reenable%20Welcome%20Dialog.png)

8. In the New Project Wizard, for the Color Mode step, select RGB_565 and hit NEXT.
9. For the Memory Size step, accept the default Flash Memory Size and hit NEXT.
10. For the Project Type step, chose the second option to create a new project using a basic template:

![Microchip Technology](images/QSG%2060%20Seconds%20New%20Project%20Wizard%20New%20Project%20Type.png)

The MHGC window should now show:

![Microchip Technology](images/QSG%2060%20Seconds%20MHGC%20Screen%20Design.png)

11. Launch the Pin Configuration tool and verify that the display is correctly setup:

![Microchip Technology](images/QSG%2060%20Seconds%20Launch%20Pin%20Config%20Tool.png)

12. Generate the application’s code for the first time. Select the Generate Code button of MHC’s window:

![Microchip Technology](images/QSG%2060%20Seconds%20Generat%20Code.png)

Save the project’s configuration (any name will do for the .xml file):

![Microchip Technology](images/QSG%2060%20Seconds%20Modified%20Config%20Save%20As.png)

Select USER_ALL as the Merge Strategy : 

![Microchip Technology](images/QSG%2060%20Seconds%20Generate%20Project%20USER_ALL.png)

Click Generate: 

![Microchip Technology](images/QSG%2060%20Seconds%20Click%20Generate.png)

Now the project’s initial software has been configured.

NOTE: Here is a brief explanation of the different merge strategies that are available:
* ALL: The user will be prompted with a merge window for all generated files. This includes files that have no user modifications but are changed because of changes in MHC configuration or component updates. (This choice is always the safest.)
* USER_ALL: The user will always be prompted with a merge window for all generated files that contain user modifications.
* USER_RECENT: The user will be prompted with a merge window for all generated files that contain user modifications.
* OVERWRITE: All generated file content will be replaced by the contents of this generate operation. All user changes will be overwritten.

Right mouse click on the project’s name and bring up the Project Properties dialog


Right mouse click on the project’s name and bring up the Project Properties dialog:

![Microchip Technology](images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

Select the debugger (here ICD 4) and the XC32 compiler (here V2.15). Then hit OK.

# Insert image here QSG 60 project properties mod
![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod.png)

If you are using the Embedded Debugger (EDBG) instead: 



![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

Build and run the project:

![Microchip Technology](images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

The follow should appear on the display:

![Microchip Technology](images/QSG%2060%20Seconds%20Final%20Display.png)

Next Steps
Learn how to add events to the project: MPLAB Harmony Graphics Library Help > Quick Start Guides > Graphics and Touch Quick Start Guides > Adding an Event to the Aria Quickstart Demonstration
Learn how to use phantom buttons to improve touch performance: MPLAB Harmony Graphics Library Help > MPLAB Harmony Graphics Composer User’s Guide > Advanced Topics > Improved Touch Performance with Phantom Buttons


## Adding an Event to the Aria Quickstart Demonstration


Summary
Provides a step-by-step guide to adding simple events to the Aria Quickstart demonstration project.
Description
This Quick Start tutorial shows how to add a simple event to the Aria Quickstart demonstration’s button. For details on how to load, build, program, and run this project, see MPLAB Harmony Graphics Library Help > Graphics Demonstrations > Demonstrations > aria_quickstart.

The steps are as follows:
Launch the MPLAB Harmony Configurator:

Open the project’s default saved state:

When the Configuration Database Setup dialog appears, just hit Launch.
Select the Graphics Composer from the MHC Pull-Down Menu which will open a
new window for the MPLAB Harmony Graphics Composer:



In step 8, below, we will change the behavior of the screen’s button by adding Pressed and Released events.
The Pressed event will change the text of the button. First, we must add the needed text. Select the Asset menu and click Strings.


Click the Add icon, , and name the new string “Ouch_String” and then select Create.


Enter the string value of Ouch! Ouch! Ouch!. Next, Select TimesNewRoman12 as the font . On completion, the screen should show:

When finished, close the String Asset dialog.
Select the Composer Screen Designer panel and select the ButtonWidget1 (“Make changes. Generate. Run”).

Under the Properties Editor panel on the right side of the screen, the properties of ButtonWidget1 should appear. Enable the Pressed and Released events:

Click the  button on the right side to bring up the Events Editor for the Pressed event and create a new action.

When the Action Edit dialog appears. Enter the name ButtonPressed and click Next.
Now select which widget the ButtonPressed event of ButtonWidget1 affects. This event can affect any of the display's widgets. However, the objective is for the ButtonPressed event to change the text of its own widget. Therefore, select ButtonWidget1 and click Next.

The next dialog window provides instructions to select the action associated with this event. There are many choices, from Adjust Position to Set Y Position, all of which are related to properties of the button widget. Select Set Text as the action, and then click Next.

In the next Action Edit Dialog window select the Ouch_String from steps 5 and 6, and then click Finish. This action resurfaces the Event Editor - Pressed dialog. Click OK to close this dialog.
Follow the same steps for the Released event, but instead create a new event named ButtonReleased. Use the same Set Text action as before, but use the Instructions string instead.
Examine the events the has been created by the Window:Event Manager menu. The Event Manager dialog is an alternative way of creating and managing graphics events for the application.

Close the Graphics Composer window and save the new design.

In the MPLAB Harmony Configurator (MHC) window save the new configuration, since it has been modified. Generate code for this new project configuration by selecting the Generate icon (  ). Select Overwrite as the Merging Strategy, since we don't need to review all the changes made to the graphics design. The select the Generate button to generate the new code that implements the events that have just been added.
Select the Run Main Project icon (  ) to build, load, and run this new configuration.
After the project has loaded, click the “Make changes. Generate. Run.” button. The button’s text should change to Ouch! Ouch! Ouch! when pressed and revert back to the original text when released.



## Enabling Demo Mode in a MPLAB Harmony Graphics Application


Summary
This section provides a step-by-step guide on how to enable Demo Mode in a MPLAB Harmony Graphics Application.
Description
Demo Mode is a feature in the MPLAB Harmony Graphics Library that enables an application to automatically replay touch input events after a specified period of idle time. This feature is useful for the application to automatically show simulated user activity, and show various screens and widgets without user input.
Demo Mode is enabled by clicking on the Aria Graphic Library component in MHC's Project Graph. Then under the component's Configuration Options panel, select "Enable Demo Mode?": 

The following table lists the Demo Mode options and their functions: 

| MHC Option| Function|
| ------------- | ------------- |
|Record Input Events |Enables input recording (touch input events are recorded and replayed).|
|Record Tick Period |Minimum time stamp interval between recorded input events.
|Maximum number of events |Size of the events list (statically allocated).|
|Idle Timeout (seconds) |Period of inactivity before Demo mode starts. The idle time-out counter resets when a touch input event occurs.|
|Replay Delay (seconds) |Delay period in after Demo mode ends and restarts.|

The Demo Mode feature can record input touch events, or load a default (programmed) list of events and replay them after the idle time-out period lapses.
To configure Demo Mode to record touch events, select the Record Input Events option in Demo Mode in MHC. This will start capturing touch input events by recording the event type and the interval between events. Intervals will be a multiple of the Record Tick Period time. The first touch event should occur before the Idle Timeout period lapses; otherwise, it will stop recording and use a default list of events, if available.
To program a default list of touch events, go to LibAria_LoadDefaultEvents(void) in libaria_demo_mode.c and call LibAria_DemoModeAddInputEvents with the desired touch parameters. This list of touch events will be loaded when Demo Mode starts.
The following figure shows the Demo Mode states and the actions in each state. 

The following table lists and describes each state:

| State| Description |
| ------------- | ------------- |
| Demo Init|Initializes data structures, launches record and idle timeout timers.|
|Demo Recording |If recording is enabled, touch events are captured to a list. Idle timeout timer is reset when a touch event occurs.|
|Demo Idle |Waits for idle timeout timer to trigger. If a touch event occurs, idle timeout timer is reset.|
|Demo Starting |Loads captured or default events list, reset application to first screen.|
|Demo Running |Replays events list. If a touch event occurs, demo is stopped and goes back to idle state. If all events have been replayed, starts replay delay timer.|
|Demo Restarting |Restarts Demo Mode after the delay timer lapses.|





