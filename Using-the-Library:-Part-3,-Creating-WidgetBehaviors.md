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
        /// Initialize your behavior's graphics here using <see cref="WidgetBehavior.Parent"/>. Called before ConnectEvents.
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