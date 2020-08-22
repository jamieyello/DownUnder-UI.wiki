### Using the Library Tutorial
  * [Part 1: Setting Up](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-1,-Setting-Up)  
  * [Part 2: Using Widgets and WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-2,-Using-Widgets-and-WidgetBehaviors)
  * Part 3: Creating WidgetBehaviors

> The tutorial ends here! This page is unfinished.

Widget behaviors are a fundamental part of the DownUnder.UI library. All behaviors that are not native to the basic Widget are implemented through WidgetBehaviors. The WidgetBehavior class is so flexible that it would not be in bad practice to implement your entire game through it.

The WidgetBehavior class is an abstract class that is inherited by a class of your making. To implement your own WidgetBehavior, you must first [create your own class](https://github.com/jamieyello/DownUnder-UI/wiki/Widget-Behaviors#template) that inherits WidgetBehavior.

To use a WidgetBehavior, you simply add it to whatever [Widget](https://github.com/jamieyello/DownUnder-UI/wiki/UI.Widget) you want to use it with.

```
TemplateBehavior my_behavior = new TemplateBehavior();
// Optional: Set any fields for your new behavior here

Widget my_widget = new Widget();
my_widget.Behaviors.Add(my_behavior)
```

See the [WidgetBehavior](https://github.com/jamieyello/DownUnder-UI/wiki/DownUnder.UI.Widgets.Behaviors.WidgetBehavior) page for more information on WidgetBehavior.

### Template
```
using DownUnder.UI.Widgets.Behaviors;
using DownUnder.UI.Widgets;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace MyNameSpace
{
    class TemplateBehavior : WidgetBehavior
    {
        /// <summary>
        /// Allows the framework identify the purpose of your behavior.
        /// </summary>
        public override string[] BehaviorIDs { get; protected set; } = new string[] { DownUnderBehaviorIDs.FUNCTION };

        /// <summary>
        /// Initialize your behavior here using <see cref="WidgetBehavior.Parent"/>. Called before ConnectEvents.
        /// </summary>
        protected override void Initialize()
        {

        }

        /// <summary>
        /// Connect all methods to the parent Widget here.
        /// </summary>
        protected override void ConnectEvents()
        {

        }

        /// <summary>
        /// Disconnect all methods from the parent Widget here.
        /// </summary>
        protected override void DisconnectEvents()
        {

        }

        /// <summary>
        /// Return the initial state of this WidgetBehavior to be used by another Widget.
        /// </summary>
        public override object Clone()
        {
            TemplateBehavior c = new TemplateBehavior();
            return c;
        }
    }
}
```

For this tutorial, we will be making a widget behavior that draws an image that bounces across the area of the widget __using the template as a starting point__.   

The `Initialize()` method is called when the behavior is added to a widget. For this behavior's purpose, this should be a good place to load the Texture2D we're going to use...(?)   

[![Apple](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/small_apple.png)](https://pixabay.com/photos/fruit-apple-png-green-cutout-1218166/)

```
Texture2D _my_apple;

protected override void Initialize()
{
    _my_apple = Parent.ParentWindow.Content.Load<Texture2D>("my_apple");
}
```

> * __Parent:__ This is the widget that owns the widget behavior you are creating.
> * __Parent.ParentWindow:__ The parent `DWindow` (your `Game` class). May or may not be null at this moment. Hmm...

This will work, right? Actually, no, this will crash. The reason why this doesn't work is that `Initialize()` is called when the behavior is added to the widget. This means that there is a possibility that the widget this is being added to *doesn't have a parent window yet.* To account for this possibility, adding a method to the Parent widget's EventHandler in the `ConnectEvents()` method is key to doing things __when they should be done__.

```
Texture2D _my_apple;

protected override void Initialize()
{
    
}

protected override void ConnectEvents()
{
    Parent.OnParentWindowSet += LoadAppleImage;
}

private void LoadAppleImage(object sender, EventArgs args)
{
    _my_apple = Parent.ParentWindow.Content.Load<Texture2D>("my_apple");
}
```

There is, also, the possibility that this behavior is being added to a widget that is already in use, a widget that will never trigger the `OnParentWindowSet` event handler, and never load the needed image. In this case, it would be correct to check for this in `Initialize()`.   

> __Note:__ The only thing that should happen in `ConnectEvents()` is exactly that... this method may be called multiple times by the framework, it would be ill-advised to load an image there. `Initialize()` will only ever be called once when the behavior is created.

```
Texture2D _my_apple;

protected override void Initialize()
{
    if (Parent.ParentWindow != null) LoadAppleImage(this, EventArgs.Empty);
}

protected override void ConnectEvents()
{
    Parent.OnParentWindowSet += LoadAppleImage;
}

private void LoadAppleImage(object sender, EventArgs args)
{
    _my_apple = Parent.ParentWindow.Content.Load<Texture2D>("my_apple");
}
```

This should account for all situations here and successfully load the image. Hooray. Now the image just has to be drawn. Making use of the `ConnectEvents()` method, you can add your own drawing code to the widget.

```
Texture2D _my_apple;

protected override void Initialize()
{
    if (Parent.ParentWindow != null) LoadAppleImage(this, EventArgs.Empty);
}

protected override void ConnectEvents()
{
    Parent.OnParentWindowSet += LoadAppleImage;
    Parent.OnDraw += DrawApple;
}

private void LoadAppleImage(object sender, EventArgs args)
{
    _my_apple = Parent.ParentWindow.Content.Load<Texture2D>("my_apple");
}

private void DrawApple(object sender, EventArgs args)
{
    Parent.SpriteBatch.Draw(_my_apple, Parent.DrawingArea.Position, Color.White);
}
```

> * __Parent.DrawingArea:__ This is the area you should be drawing to. The area of the widget in the screen. Due to the framework on occasion using buffers, which will displace the "origin" of `SpriteBatch.Draw()`, this should be used to determine where to draw. Note that `DrawingArea` is more resource-intensive than `Area`, so it should not be used more than once in a drawing method if possible.