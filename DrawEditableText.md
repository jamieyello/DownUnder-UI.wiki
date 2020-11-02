> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

## Summary

[DrawEditableText.cs](https://github.com/jamieyello/DownUnder-UI/blob/master/UI/Widgets/Behaviors/Visual/DrawTextBehaviors/DrawEditableText.cs)

This behavior will make the widget a text editing field. Settings can be changed to change the nature of the text editor. This WidgetBehavior will implement [`DrawText`](https://github.com/jamieyello/DownUnder-UI/wiki/DrawText) automatically if one does not already exist within the widget.

> Notes: Consider using [`BasicWidgets.SingleLineTextEntry()`](https://github.com/jamieyello/DownUnder-UI/wiki/Basic-Widgets) instead, or setting `Widget.VisualSettings.VisualRole` to `VisualRoleType.text_edit_widget` to maintain visual theme consistency.

## Properties

**[DrawEditableTextSettings](https://github.com/jamieyello/DownUnder-UI/wiki/DrawEditableTextSettings)`Settings`:** Settings that define how the text field should behave, the kind of input it should accept, and other settings.

***

**`bool EditingEnabled`:** When set to true, the user is allowed to edit the text. Default is true.

***

**[DrawText](https://github.com/jamieyello/DownUnder-UI/wiki/DrawText)`BaseBehavior`:** Use to access the [DrawText](https://github.com/jamieyello/DownUnder-UI/wiki/DrawText) behavior this behavior is using.
> Notes: This this member will return null until this behavior is added to a widget.

## Example

