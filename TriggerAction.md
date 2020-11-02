> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

## Summary
This behavior will set off the defined `WidgetAction` when the defined `EventHandler` is invoked.

## Properties
- **`WidgetAction Action`:** The action that will be triggered by the given `EventHandler`.

***

- **`string NameofEventHandler:`** The *name* of the widget EventHandler that will add the action to the widget.

> __Notes:__ Use the `nameof()` C# expression (or your language's equivalent) to set this consistently. Can be set through the constructor.

***

- **`bool CloneAction:`** __Description:__ When set to true, the given action will be cloned.
> __Notes:__ Should generally be left true.

## Example

`// Spawn a new Widget below this widget when this widget is clicked
Widget widget = new Widget();
widget.Behaviors.Add(new TriggerAction(new AddMainWidget(new Widget()) { LocationOptions = new SideOfParent( { ParentSide = Direction2D.down, ParentUp = 1 }}));`