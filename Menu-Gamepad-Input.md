# The Problem
In Unreal 4.27, the CommonUI plugin does not work correctly. The only option I know of is to use the On_KeyDown override function.

# Remapping Input
Still no solution. I'd like to be able to remap control menu interaction buttons on the gamepad. At the moment, the function currently uses a [string select](https://blueprintue.com/blueprint/t1889zc2/) to check which button is being pressed - which can't be remapped.

# Input Interface
Because OnKeyDown only works while the widget is focused, most of the menu interaction has to happen on one widget (or I have to copy-paste the same function into multiple widgets, and any time I decide to change the controls I have to go through every widget). To accomplish this, I will use an interface to pass commands down to child widgets.

NOTE: Focus CANNOT be forced to stay on the one widget because text input boxes REQUIRE focus to accept keyboard input.

At the moment, the interface consists of:
* Nav_RightTab - used to navigate between subpages on a page. IE, switching between tabs.
* Nav_LeftTab - used to navigate between subpages on a page. IE, switching between tabs.
* Nav_Right
* Nav_Left
* Nav_Up
* Nav_Down
* Nav_Accept - used to interact with buttons
* Nav_Back - used to retreat out of a page back to the main menu

Which represent most actions required by a menu system.

Current limitations of the system include:
* Text Input is not implemented, need to test if keeping focus on the top widget is required.
* Input is always consumed at the lowest point, if a widget does not pass down interface messages, then sub-widgets will not receive input.