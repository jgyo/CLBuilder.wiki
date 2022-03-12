**ACDB** is an acronym for "Aircraft Checklist Database Builder." I wrote the program to help users create interactive TTS checklists for [Axis and Ohs](https://axisandohs.weebly.com/) (*AAO*).

As described in [Lorby "Axis and Ohs" for Microsoft Flight Simulator Documentation](https://axisandohs.weebly.com/uploads/6/0/8/2/60827113/lorbyaxisandohs_msfs_documentation.pdf), "AAO has a hard coded [*sic*] feature to run interactive checklists. Checklists are RPN script files with a special format" (p. 93). An example is given for the A320 Before Start checklist.

```
<Macro Name="FOSPEAK">VOICE:Microsoft Zira Desktop) (VOICERATE:0) (VOICEVOLUME:75) (SPEAK</Macro>
(@FOSPEAK:Before start checklist) (WAIT:4000)
[](@FOSPEAK:fueling)
[0] (@FOSPEAK:checked)
[](@FOSPEAK:chocks)
[0] (@FOSPEAK:removed)
[](@FOSPEAK:traffic cones)
[0] (@FOSPEAK:clear)
[](@FOSPEAK:A P U)
[0] (@FOSPEAK:checked on)
[](@FOSPEAK:A P U bleed)
[0] (@FOSPEAK:checked on)
[](@FOSPEAK:external power)
[0] (@FOSPEAK:disconnected)
[](@FOSPEAK:doors)
[0] (@FOSPEAK:closed)
[](@FOSPEAK:beacon)
[0] (@FOSPEAK:checked on)
(WAIT:1500) (@FOSPEAK:before start checklist complete, pushback is next)
```

In addition to the checklist scripts (one for each checklist of an aircraft), there is also a control script needed to call each of the checklists in order when they are required.

Although the script files are not terribly complicated, they can be tedious to write. One has to take care that each line carefully follows the format that *AAO* expects. If an error is made, the script will fail to run correctly, and the results are unpredictable.

**ACDB** eliminates that tedium and makes it easy to create the checklist and control scripts that *AAO* needs. Let's take a quick look at the user interface.

There are two main windows in **ACDB**: the control data editor, and the checklist data editor.

## The Control Data Editor
