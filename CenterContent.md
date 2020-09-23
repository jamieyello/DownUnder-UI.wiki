> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

# Summary
[CenterContent.cs](https://github.com/jamieyello/DownUnder-UI/blob/master/DownUnder/UI/Widgets/Behaviors/Functional/CenterContent.cs)

There are times where you want the content within a 'Widget' to always center itself. This can be a difficult thing to account for, given cases where it's hard to tell where exactly the center is. `CenterContent` will set the 'Widget.Scroll' property to a place where all contained widgets will be nicely centered.

# Properties
 - None

# Example
The following code creates a login UI.

```
public static Widget LoginLayout()
{
    Widget layout = new Widget { ChangeColorOnMouseOver = false };
    Widget inner = new Widget { Size = new Point2(370, 270) };
    //inner.Behaviors.Add(new CenterContent());

    inner.Behaviors.Add(new PinPosition { Pin = InnerWidgetLocation.Centered });
    inner.ChangeColorOnMouseOver = false;

    Widget username_entry = new Widget { Position = new Point2(100, 0), Width = 150, Height = 40 };
    Widget password_entry = new Widget { Position = new Point2(100, 60), Width = 150, Height = 40 };
    Widget username_label = new Widget { Position = new Point2(0, 0), Width = 60, Height = 40, DrawBackground = false, DrawOutline = false };
    Widget password_label = new Widget { Position = new Point2(0, 60), Width = 60, Height = 40, DrawBackground = false, DrawOutline = false };
    Widget login_button = new Widget { Area = new RectangleF(100, 120, 150, 40) };

    username_label.Behaviors.Add(new DrawText { Text = "Username: " });
    password_label.Behaviors.Add(new DrawText { Text = "Password: " });
    login_button.Behaviors.Add(new DrawText { Text = "Login", TextPositioning = DrawText.TextPositioningPolicy.center });

    username_entry.Behaviors.Add(new DrawEditableText());
    password_entry.Behaviors.Add(new DrawEditableText());

    username_entry.Behaviors.GetFirst<DrawText>().ConstrainAreaToText = false;
    password_entry.Behaviors.GetFirst<DrawText>().ConstrainAreaToText = false;

    inner.Add(username_label);
    inner.Add(password_label);
    inner.Add(username_entry);
    inner.Add(password_entry);
    inner.Add(login_button);

    layout.Add(inner);

    return layout;
}
```

![Offset Login](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/offset_login.PNG)

The issue is obviously that it's not centered, and looks quite ugly. We can fix this by uncommenting the `//inner.Behaviors.Add(new CenterContent());` line. This makes the `Scroll` field of the `inner` widget automatically line up with the center of the content.

![Centered Login](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/centered_login.PNG)