The purpose of the visualisation screen is to provide a method of testing, developing and commissioning axes of motion by providing a GUI to the motion function blocks available in the "Axis Drive Function Block".
This provides a two part service by enabling verification of new software additions to the drive function block and testing physical axes. Many of these function blocks are not available through the normal NC-Online axis environment or are located deep within menus.

The following is a quick break-down of some of the visualisation elements in its current state of development and how to use the screen:

Firstly you will need to select the axis you would like to work with (AXIS SELECT in top left corner). At the moment, axes do not have physical names and are represented simply by a integer position in an array, it is up to the developer/user to ensure that the numbered axis they have selected is correctly linked (PLC link in NC environment) to the right axis. (Guide for this to come soon).
The next step is to enable the axis through the power interface (1.):
EN: Enable the axis
FW: Enable forward/positive motion of the axis
BW: Enable backward/negative motion of the axis
Override: (The percentage slider) This sets the scaling of velocity commands issued i.e. you could fix the velocity and change the override to slow the axis motion.
Note that if physical hardware is linked to the enableFW and enableBW bools of the axis then it will not be possible to set these through the visulisation but if no hardware is linked they can be set.

Boxes 2 and 3 allow a string input for a name and description of the axis respectively. This is currently not retained by the PLC so changing the configuration will reset these to blank.

For single axis gearing, the master axis can be selected through box 4; as for axis select, this is an integer representation and it is up to the user to ensure correct linking for now. Below this box the numerator and denominator can be set, for consistency with the multi-master gearing and the PLCOPEN standard, the numerator can be non-integer (so just use as a ratio) and the denominator can only be an integer.
For multi-master, in the MULTI-GEARING box, up to 4 masters can be selected for the slave axis. Box 6 shows the name (from box 2) that was set for that axis and is provided just for information, box 7 is used to set the gearing ratio for that master.
It is important to understand that software gearing can be thought of as exactly like real-life gearing as in you are setting a velocity ratio between two or more axes, the position at coupling has no impact on either the slave or axis.

The other notable control on this screen is the Enable V and Enable H buttons, these were added to allow output slice control of the limit switches for the CRISP slit set, it has not been decided how these will be implemented yet.

[[images/visuBasicGuide.png]]