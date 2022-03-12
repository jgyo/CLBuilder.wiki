The checklist data editor window is opened by clicking the "Open" button on any checklist control within the control editor window's checklist list.

![2022-03-12_10-11-31](https://user-images.githubusercontent.com/2886615/158025684-13328f3d-8f3b-49fc-9e83-81259101dc49.gif)

A new (empty) checklist editor will look like this:

![Snag_dc59a04](https://user-images.githubusercontent.com/2886615/158025751-834bac7f-8cec-4112-89b4-904680c62959.png)

Starting at the top and working down you will see a "Name" field (a short name to identify the checklist) and a "Title" (possibly the same as "Name," but usually a little longer). An example of "Name" and "Title" might be "preflight" and "preflight inspection." These are the same as the "Name" and "Title" fields in a checklist control on the [Control Data Editor](Using-the-Control-Data-Editor).

And then finally, there is a list box where instructions can be added, removed, and manipulated with the list control buttons at the bottom of the list box. Each added instruction will look like this:

![Snag_dceccef](https://user-images.githubusercontent.com/2886615/158026094-c719613d-dcf0-4f16-996d-7b84e42e9a65.png)

In each instruction control, you should provide an "Instruction" to be given, a "Checked Response" to be expressed after the instruction has been followed, and an "Option." The first two fields will be expressed by *AAO* using TTS. Abbreviations should be entered with spaces between the letters so TTS will read the letters out rather than trying to pronounce what it "thinks" is a word.

The default value for the "Option" field is the numeral "0," which tells *AAO* to add a one-second delay before expressing the checked response. For a longer delay, you can enter a delay value in milliseconds starting at a minimum of 1500. Optionally, you can enter RPN code here that will cause *AAO* to wait until a condition within the code is met. Read about this feature on page 94 of [Lorby AAO MSFS Documentation](https://axisandohs.weebly.com/uploads/6/0/8/2/60827113/lorbyaxisandohs_msfs_documentation.pdf). Be aware, however, that a mistake in this code may produce unexpected results.