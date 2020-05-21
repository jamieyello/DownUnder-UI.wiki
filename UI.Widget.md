### Current Functionality:

Widgets are the most fundamental part of the UI system. As an abstract class, it must be inherited by a basic widget. Widget will handle most of the basic work, but Base Widgets are responsible for providing their children to draw and update, as well as handling the removal of children.

To add additional functionality to a Widget, it shouldn't be inherited, rather an existing base Widget should be used with custom WidgetBehaviors/WidgetActions.

### Future Design Goal:

Only very basic behaviors that are fundamental to UI should be implemented natively in Widget and its base classes. The majority of features implemented in Widget are done, more advanced functionality should be added on through WidgetBehavior, a class that makes use of Widget's EventHandlers. In the future, the line where basic behavior and extra feature lies should be reconsidered as to not impose any kind of standard on the user. (Things such as scroll bars.)

For example, there are currently Widgets that have an inheritance hierarchy of 3 (`PropertyGrid`, `ObjectLabel`, `SpacedList`). These go against the design philosophy and should also be turned into base widgets with WidgetBehaviors.

## Base Widgets
 - BorderedContainer
 - Button
 - Grid
 - Label
 - [Layout](https://github.com/jamieyello/DownUnder-UI/wiki/UI.Layout)
 - SpacedList

# Properties
> **_NOTE:_**  Many properties are not listed because they will be removed/moved later.

## string Widget.Name 
{ get; set; }

The name of this Widget. No function internally.

## DrawingModeType Widget.DrawingMode
{ get; set; }

How this Widget will draw to the DWindow. If set to DrawingModeType.direct, it will be drawn to whatever buffer is currently being used. This is the fastest way of rendering if no special effects are needed. If set to DrawingModeType.use_render_target, it will be drawn before other Widgets to its own buffer, invoking OnDrawOverlayEffects and OnDrawRenderEffects to trigger additional effects.

## DiagonalDirections2D Widget.SnappingPolicy
{ get; set; }

How the Widget will space itself in a parent Layout. Currently needs reworking.

## bool Widget.EnterConfirms
{ get; set; }

When set to true, the Widget will use the UIInputState.Confirm input to trigger the OnConfirm event. When set to false, the Enter input can be used for other things, such as line breaks in text boxes.

## bool Widget.IsFixedWidth
{ get; set; }

When set to true, the Widget will reject attempts to resize its Width, locking its current Width value in place.