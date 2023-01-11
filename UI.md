The current UI system is a frankenstein between my own implementation and CommonUI

CommonUI Input reference
https://dev.epicgames.com/community/learning/talks-and-demos/k88P/lyra-cross-platform-ui-development

The commonUI migration is a WIP

#Input

To get input to a widget, it must derive from UXUserWidget or UCommonActivatableWidget
and call ActivateWidget() on it.

When using TabLists, the input must be defined in a data table:
InputData_DataTable

-You MUST set in the parent widget's properties panel for TabList the input data table entries set and Auto Listen for Input should be set to true, i dont currently know how to manually get it to listen

References:
https://sharundaar.github.io/unreal-ui-input-routing.html
