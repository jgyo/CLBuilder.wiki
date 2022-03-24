After creating checklist scripts with **ACDB**, you need to configure AAO to execute the scripts. This page will describe the process for doing that. You might change something here or there, but the main steps will be the same as described here.

First, you need to create a script to run the checklist scripts.

1. Within AAO, click "Offline Mode" in the upper right corner of the main window.
2. Click on "OFFLINE MODE - CLICK HERE TO SELECT CONFIGURATION."
3. Select the configuration you want to use the checklist scripts in, and click "Load."
4. In the "Scripting" menu, click "RPN Script Editor."
5. In the RPN editor, enter a name in the "Script title" field at the top of the window.
6. In the "Script group" field, enter "Checklists" to group similar scripts later.
7. In the large edit box, enter the following text:

```
(SCRIPTFILE:<path>\<prefix>_checklist_control.txt)
```

Substitute appropriate values for "<path>" and "<prefix>" where "<path>" refers to the relative path from the AAO "Scripts" folder to where the scripts are saved, and "<prefix>" refers to the prefix of the checklist control script file. These values would be the same unless you modified something from how **ACDB** works typically.

Here is an example script created to execute a control script for the K100:

![Snag_1af47f19](https://user-images.githubusercontent.com/2886615/159908522-75be4bde-bdd8-44a0-beaa-b2a8612deed8.png)

8. Close the RPN Script Editor.

Next, you need to assign at least two buttons, one to execute the little script you just created and another to indicate that a checklist item has been checked.

Create a "Start Checklist" button like this:

1. Click the plus button under "Assigned Buttons."
2. Click on the "Key Down Event" field.
3. Open the "Checklists" group by double-clicking it.
4. Double-click the name of the script you just created. It will look like this:

```
Checklists-<title>: RPN
```

Where "<title>" is the script title you gave to the script in step 5 above.

5. Select the button and device you want to associate with this event by exercising the control on your connected device.

Create a "Checked" button like this:

6. Click "Add."
7. Click the plus button under "Assigned Buttons" again.
8. Click on the "Key Down Event" field.
9. Open the "Audio Checklist" group by double-clicking it.
10. Double-click "AAO_CL_CHECKED: Advance to next checklist item."
11. Select the button and device you want to associate with this event by exercising the control on your connected device.
12. Click "Add."

That's it! The first button will run the little script that calls the control script created by **ACDB**. That script will call the checklists you made for a specific aircraft in order. Clicking the second button indicates that a checklist item is complete and to continue to the next item until all checklist items have been covered. Clicking the first button again will bring up the following checklist and go through it.

Enjoy