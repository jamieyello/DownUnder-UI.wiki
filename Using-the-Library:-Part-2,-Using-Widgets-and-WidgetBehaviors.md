### Using the Library Tutorial
  * [Part 1: Setting Up](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-1,-Setting-Up)  
  * __Part 2: Using Widgets and WidgetBehaviors__
  * [Part 3: Creating WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-3,-Creating-WidgetBehaviors)

Widgets are the main utility of this library. A widget is a blank rectangular visual object that has just basic functionality in a UI. In `Widgets.Children`, you can access all the widgets owned by a widget. By calling `Widget.Children.Add()` (or `Widget.Add()`), you can add child widgets.   

The `DWindow.MainWidget` field you create in your main `Game` class is the widget that will be updated and drawn to the screen. Adding widgets to this widget is how you build your UI. This can be done in your `Game.LoadContent()` method.

```
protected override void LoadContent()
{
    _spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    dWindow = new DWindow(GraphicsDevice, this);

    // DWindows need a spritefont to draw text
    dWindow.WindowFont = Content.Load<SpriteFont>("my_font");

    // Set the window's main widget. This will be displayed and resized with your window.
    dWindow.MainWidget = new Widget();

    // Give your UI the standard behaviors for a desktop environment.
    dWindow.MainWidget.Behaviors.GroupBehaviors.AddPolicy(GroupBehaviorCollection.StandardPC);

    // Add a new widget to your layout.
    dWindow.MainWidget.Add(new Widget());
}
```

This will give you the default empty layout. Adding the `StandardPC` `GroupBehaviorCollection` will give your UI a set of behaviors that will be passed down to all children, these are things such as scrollbars. This should generally be used unless you don't want those behaviors.

Adding a widget using the following code will add a small square to the top left corner of the window.

```
    // TODO: use this.Content to load your game content here
    MainWidget.Add(new Widget());
```

![New Layout](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/empty_project_with_single_widget.png)

You can do much more with this though. Try changing the new widget's fields and adding different behaviors.

```
protected override void LoadContent()
{
    _spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
    dWindow = new DWindow(GraphicsDevice, this);

    // DWindows need a spritefont to draw text
    dWindow.WindowFont = Content.Load<SpriteFont>("my_font");

    // TODO: use this.Content to load your game content here
    Widget new_widget = new Widget();

    // Set the widget's position in the window
    new_widget.Position = new Point2(30, 30);

    // Set the widget's size
    new_widget.Size = new Point2(100, 70);

    // Let the user resize the widget, and restrain it to only allow down and right side resizing.
    new_widget.UserResizePolicy = Widget.UserResizePolicyType.allow;
    new_widget.AllowedResizingDirections = Directions2D.DR;

    // Create a new behavior and add it to the widget
    DownUnder.UI.Widgets.Behaviors.Visual.DrawText text_behavior = new DownUnder.UI.Widgets.Behaviors.Visual.DrawText();
    text_behavior.Text = "Widgets are flexible and easy to use!";
    new_widget.Behaviors.Add(text_behavior);

    dWindow.MainWidget.Add(new_widget);
}
```

![A Flexible UI](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/a_flexible_ui.png)