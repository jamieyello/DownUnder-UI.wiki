> This page is a WIP and many pages are not written yet.

Below are the notable built-in WidgetBehaviors of the DownUnder.UI library, along with a short description of their purpose and behavior.

[Also see: **WidgetBehavior**](https://github.com/jamieyello/DownUnder-UI/wiki/WidgetBehavior)

***

## Basic Utility
Behaviors that are used for basic functionality.

 - [TriggerAction](https://github.com/jamieyello/DownUnder-UI/wiki/TriggerAction)
> Used to "connect" `WidgetActions` to widget event handlers. Used to trigger actions from user input.
 - [PinWidget](https://github.com/jamieyello/DownUnder-UI/wiki/PinWidget)
> Used to "pin" the widget's position/size to some position within the parent widget.

***

## Visual User Interface
Behaviors that add visuals that help the user use the user interface.

 - [ScrollBar](https://github.com/jamieyello/DownUnder-UI/wiki/ScrollBar)
> Adds a top and bottom scrollbar. Are displayed automatically when the contents of a widget exceed the widget's bounds.
 - [DrawText](https://github.com/jamieyello/DownUnder-UI/wiki/DrawText)
> A simple behavior that draws text within the widget.
 - [DrawEditableText](https://github.com/jamieyello/DownUnder-UI/wiki/DrawEditableText)
> Like `DrawText`, except editable by the user.

***

## Inner Widget Formatting
Behaviors that format the widgets inside of itself and force them to act in a certain way.

 - [GridFormat](https://github.com/jamieyello/DownUnder-UI/wiki/GridFormat)
> Adds a grid of widgets that will be automatically kept aligned should the parent widget or any contained widgets be resized.
 - [BorderFormat](https://github.com/jamieyello/DownUnder-UI/wiki/BorderFormat)
> Adds a layout of (up to) 5 new widgets. One for the top, bottom, left side, right side, and center. Used to add bordering widgets to a widget that will automatically align.
 - [SpacedListFormat](https://github.com/jamieyello/DownUnder-UI/wiki/SpacedListFormat)
> Aligns all children of the widget in a spaced list like a list of icons. If interpolation is defined it will animate the widgets to move from place to place.
 - [CenterContent](https://github.com/jamieyello/DownUnder-UI/wiki/CenterContent)
> Sets `Widget.Scroll` to always center the child widgets.

***

## Cosmetic
Behaviors that serve no purpose other than to help your interface look good.

 - [PopInOut](https://github.com/jamieyello/DownUnder-UI/wiki/PopInOut)
> Adds a small animation to the widget that will display on creation. If defined, it will add a closing animation as well.
 - [ShadingBehavior](https://github.com/jamieyello/DownUnder-UI/wiki/ShadingBehavior)
> A simple gradient and border shading visual effect. A good example of how MonoGame effects can be used to shade widgets.
- [DragOffOutline](https://github.com/jamieyello/DownUnder-UI/wiki/DragOffOutline)
> Used in conjunction with `DragAndDropSource`, this will display a small animation to represent the object being dragged.
 - [Draw3DCube](https://github.com/jamieyello/DownUnder-UI/wiki/Draw3DCube)
> Draws a 3D "cube". A good example of how graphics and game environments can be done within a widget.

***

## Other Utilities
 - [DragAndDropSource](https://github.com/jamieyello/DownUnder-UI/wiki/DragAndDropSource)