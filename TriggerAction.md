> This description is part of the [native WidgetBehaviors collection.](https://github.com/jamieyello/DownUnder-UI/wiki/Native-WidgetBehaviors)

# Summary
This behavior will set off the defined `WidgetAction` when the defined `EventHandler` is invoked. The 

# Properties
- `WidgetAction Action;`
> __Description__: The action that will be set off.

> __Necessary__: Yes

> __Default__: null

> __Notes:__ Can be set through the constructor.

***

- `string NameofEventHandler;`
> __Description:__ The name of the widget EventHandler that will add the action to the widget.

> __Necessary:__ Yes

> __Default:__ null

> __Notes:__ Use the `nameof()` C# expression (or your language's equivalent) to set this consistently. Can be set through the constructor.

***

- `bool CloneAction;`
> __Description:__ When set to true, the given action will be cloned.

> __Necessary__: No

> __Default__: true

> __Notes:__ Should generally be left true.