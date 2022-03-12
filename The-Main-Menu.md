The main menu is at the top of the [Control Data Editor](Using-the-Control-Data-Editor). The main menu contains two sub=menus, "File" and "Options." The "File" menu has options you would expect to find within it.

![Snag_dea28f6](https://user-images.githubusercontent.com/2886615/158027121-85764c54-d89e-498c-8043-55708f39b948.png)

"New" will start a new (and mostly empty) checklist database.

"Open" will allow you to open a checklist database that has been previously saved.

"Save" will attempt to save the current database to a file that has been previously specified. If no file has been set, "Save" will behave similarly to the "Save as" option.

"Save as" will allow you to save the current database to a file that you must specify.

"Build" will build and save the RPN scripts based on the data specified in the current database.

"Exit" will cause the program to close.

Except for the "Save" and "Save as" options, these commands have the potential of causing changes to the current database to be lost if they are executed before changes are saved. **_Important:_** **ACDB** does not check to ensure that data has been saved. Instead, **ACDB** will display the following warning before executing these options.

![Snag_df54003](https://user-images.githubusercontent.com/2886615/158027572-8a3483c5-7116-4173-a07b-c378cbdac25b.png)

The user can choose whether to continue with the operation or to cancel the process based on his knowledge of the current status of the database. It is up to the user to ensure that he has saved the data that he or she wants to keep.

The user can prevent this warning from appearing by unchecking the "Continue to show this warning" checkbox at the bottom of the warning dialog box.

There is one option in the "Options" menu.

![Snag_dfa4599](https://user-images.githubusercontent.com/2886615/158027768-30dd0e75-104f-48ff-bff5-da417e04d7fb.png)

By checking or unchecking the "Show save warning" option, the user may control whether the save warning described above is enabled or disabled.