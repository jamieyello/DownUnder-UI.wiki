> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

## Summary

[DrawText.cs](https://github.com/jamieyello/DownUnder-UI/blob/master/UI/Widgets/Behaviors/Visual/DrawText.cs)

Draws a simple string of text to the screen within a Widget.

## Properties

**`string Text`:** The text string that will be drawn to the screen.

***

**`XTextPositioningPolicy XTextPositioning`** An enum representing where the text will be drawn horizontally.

***

**`YTextPositioningPolicy YTextPositioning`:** An enum representing where the text will be drawn vertically.

***

**`bool ConstrainAreaToText`:** When set to true, the `Widget.MinimumSize` minimum size will be set to account for the text. The widget will get bigger to contain the text.

***

**`bool Visible`:** When set to false the text will not be drawn. Default is true.

***

**`float SideSpacing`:** How far away from the sides the text will be positioned. The default value is 3.

## Example

```
result = new Widget();
DrawText text = new DrawText()
{
    XTextPositioning = DrawText.XTextPositioningPolicy.center,
    YTextPositioning = DrawText.YTextPositioningPolicy.center
};
text.Text = "Text to draw"

result.Behaviors.Add(text);
```