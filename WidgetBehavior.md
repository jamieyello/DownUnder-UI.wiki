Widget behaviors are a fundamental part of the DownUnder UI framework. They provide a hook to do anything you want graphically or functionally with a widget. They can be added to your widget with `Widget.WidgetBehaviors.Add()`.

### Also see:
 - [Native WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)
 - [`WidgetAction`](https://github.com/jamieyello/DownUnder-UI/wiki/WidgetAction)

`WidgetBehavior` is an abstract class that must be inherited to use. There are several abstract methods that must be implemented.

## Abstract Members

**string [] BehaviorID:** A `string[]` that contains several tags used by the framework to identify the purpose of your behavior. By default, it can be left as `{ DownUnderBehaviorIDs.FUNCTION }`, which will tell the framework it is a necessary behavior that will not be disabled. Setting it to something like `{ DownUnderBehaviorIDs.COSMETIC_HIGH_PERFORMANCE }` will tell the framework that it can be disabled for performance reasons. Using in tandem with DisallowedIDs will allow you to prevent certain widgets from using your behavior in an agnostic way.

> An example of how this might be used; The scroll bar is implemented through a widget behavior, in the `GroupBehaviorManager`. The scroll bar is enabled automatically when its children's area exceeds its own. The GroupBehaviorManager will check the BehaviorID to see if the given behavior is a scroll enabling behavior (in this case `DownUnderBehaviorIDs.SCROLL_FUNCTION`). If the widget it's trying to implement it in has that same tag in the `List<string>` `Widget.Behaviors.GroupBehaviors.AcceptancePolicy.DisallowedIDs`, it will not add it to the widget. In this way, scrolling behaviors can be easily not added to widgets that are marked as not scrollable.

**void Initialize():** This is called when the behavior is added to its parent widget. This will only happen once, as behaviors cannot be reused without cloning.

> Note: Constructors can be used as well, as long as there is one parameterless constructor. It's not necessary to call `base()`.

**void ConnectEvents():** Add any events to the parent here. This may be called multiple times by the framework, so no other logic should go here.

**void DisconnectEvents():** Remove any events that were added in ConnectEvents. It's important to do this to prevent unpredictable behavior, as well as preventing memory leakage. The C# garbage collector cannot delete your behavior if there are still references to it!

**object Clone():** The framework will clone your behavior very often. If there is something not working right in your behavior, make sure your Clone method is up to date.

> Note that it's not necessary to create a "perfect" clone, it should only create the initial state of your behavior by cloning your behavior's settings. For example, graphic related items that are created in your initialize method should not be recreated.

## Base Members

**Widget Parent:** The `Widget` this behavior belongs to.

**bool HasParent:** Returns true if `Parent` is not null.

**bool IsSubBehavior:** Returns true if this behavior implements the `ISubWidgetBehavior` interface.

**ISubWidgetBehavior<WidgetBehavior> AsSubBehavior:** Returns this behavior cast as an `ISubWidgetBehavior<WidgetBehavior>` interface.

**Type BaseBehaviorType:** Returns the type of the behavior this behavior inherits from (if `ISubWidgetBehavior` is implemented).

**void SetTag():** This is used to keep track of widgets using strings. For example, [`BorderFormat`](https://github.com/jamieyello/DownUnder-UI/wiki/BorderFormat) uses tags to keep track of what sides each widget is designated to. The `WidgetBehavior` type that sets the tags is the only type that can access the tags.

**string GetTag():** Read the tags set by the `WidgetBehavior`.

##

## Good Practice Points
 - Without properly setting members, a `WidgetBehavior` is allowed and expected to crash.
 - A `WidgetBehavior` must have a parameterless constructor (or no constructor).
 - A `WidgetBehavior` must be able to repeatedly disconnect and connect all events (if any) in the given `ConnectEvents()`/`DisconnectEvents()` methods.
 - The `Clone()` method is only used to recreate the initial state of the behavior (to be used by another `Widget`), not the exact same state of the behavior.
 - A `WidgetBehavior` must not directly add additional `WidgetBehavior`s. Things will get messy if you try to do this. Use `IHostWidgetBehavior` to accomplish this.

## Template WidgetBehavior
    using System;
    using System.Collections.Generic;
    using System.Text;

    namespace DownUnder.UI.Widgets.Behaviors.Visual
    {
        class NewBehavior : WidgetBehavior
        {
            public override string[] BehaviorIDs { get; protected set; } = new string[] { DownUnderBehaviorIDs.FUNCTION };
            
            /// <summary> Called when the parent widget is set. Use for initialization logic. </summary>
            protected override void Initialize()
            {
            }

            /// <summary> All Events should be added here. </summary>
            protected override void ConnectEvents()
            {
                Parent.OnUpdate += Update;
                Parent.OnDraw += Draw;
            }

            /// <summary> All Events added in ConnectEvents should be removed here. </summary>
            protected override void DisconnectEvents()
            {
                Parent.OnUpdate -= Update;
                Parent.OnDraw -= Draw;
            }

            /// <summary> Return a copy of this behavior. This is used internally by the framework. </summary>
            public override object Clone()
            {
                NewBehavior c = new NewBehavior();
                return c;
            }

            void Update(object sender, EventArgs args)
            {
            }

            void Draw(object sender, WidgetDrawArgs args)
            {
            }
        }
    }