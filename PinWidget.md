> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

## Summary
[PinWidget.cs](https://github.com/jamieyello/DownUnder-UI/blob/master/UI/Widgets/Behaviors/Functional/PinWidget.cs)

Used to "pin" the widget's position/size to some position within the parent widget.

## Properties

**`InnerWidgetLocation Pin`:** How this widget should be pinned to the parent. Can be set to 
```
InnerWidgetLocation.Centered
InnerWidgetLocation.TopLeft
InnerWidgetLocation.TopRight
InnerWidgetLocation.BottomLeft
InnerWidgetLocation.BottomRight
```

## Example
```
// The following will keep my_widget centered inside its parent.
my_widget.Behaviors.Add(new PinWidget { Pin = InnerWidgetLocation.Centered });
```