> **_NOTE:_** This page is completely unfinished.

### Current Functionality:

Widgets are the most fundamental part of the UI system. A Widget only provides very basic functions, additional behavior is implemented through WidgetBehaviors, allowing for very unrestricted use.

### Future Design Goal:

Only very basic behaviors that are fundamental to UI should be implemented natively in Widget. The majority of features implemented in Widget are done, more advanced functionality should be added on through WidgetBehavior, a class that makes use of Widget's EventHandlers.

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