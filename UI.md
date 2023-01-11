The current UI system is a frankenstein between my own implementation and CommonUI

The commonUI migration is a WIP

# Input

To get input to a widget, it must derive from UXUserWidget or UCommonActivatableWidget
and call ActivateWidget() on it.

When using TabLists, the input must be defined in a data table:
InputData_DataTable

-You MUST set in the parent widget's properties panel for TabList the input data table entries set and Auto Listen for Input should be set to true, i dont currently know how to manually get it to listen

# Focus

TODO: Add back in the menu fade transitions, right now they dont work because you cant focus on a button that is considered invisible, so it breaks the focus and you cant gain it back with purely a gamepad

Restoring focus on navigation event

Tip from Sharundaar in BenUI Discord:

My current stack has a Layer at the top level where everything is attached to, and when an input bubbles all the way to it, I check if it's a navigation input, check if I have a "Last valid focused element" (captured by registering to the OnFocusChanging Slate global event), and if none is found, well find one and give it focus
FSlateApplication::Get().OnFocusChanging().AddUObject(this, &UNGFocusSystem::OnFocusChanging);
what you could do is every time the focus is set to something valid (meaning a widget in your UI stack), save that element with a WeakPtr and restore focus to it when some nav input is done

# Player Controller
IMPORTANT NOTE: For some reason when I was trying to use enhanced input for the pause menu button
When I would unpause and give input back to Game Only mode on the player controller
The next pause input (after unpausing) would be ignored, I fixed this by adding a
remove mapping context and corresponding add mapping context upon pausing/unpausing the menu
for the default control schemes, I have no idea why this fixed anything but it did

# Editor
Add BP editor scripts to toolbars
https://twitter.com/MilkyEngineer/status/1379644279480446982

# References:
https://sharundaar.github.io/unreal-ui-input-routing.html

**CommonUI Input reference**
https://dev.epicgames.com/community/learning/talks-and-demos/k88P/lyra-cross-platform-ui-development
