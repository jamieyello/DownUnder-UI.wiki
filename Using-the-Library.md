> __WARNING: This guide is not finished and does not work.__

Currently DownUnder.UI just supports Windows. To create a new project, use the "MonoGame Windows Project" as the starting template.

![New Project](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/create_new_project_window.png)

First, you will need to create a reference to the DownUnder.dll file you can download manually. In your solution explorer; right click on References => Add Reference... => Browse => Select DownUnder.dll. In the future, there will be a NuGet package that will streamline this.

In the future templates will be provided, or rather usage will be made less invasive. Until then the template just needs to be modified slightly.

In your Game1.cs file, replace

```
public class Game1 : Game
```

with

```
public class Game1 : DWindow
```

Replace your Game1 constructer with `public MainWindow(DWindow parent = null) : base(parent)`. Remove the GraphicsDevice creation, the base DWindow class manages its own GraphicsDevice.

```
public MainWindow(DWindow parent = null) : base(parent)
{
    Content.RootDirectory = "Content";
}
```

Replace `base.Draw(gameTime);` with `DrawDWindow(gameTime);` in your Draw() method.

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);
    // TODO: Add your drawing code here
            
    DrawDWindow(gameTime);
}
```

Replace `UpdateDWindow(gameTime);` with `UpdateDWindow(gameTime);` in your Update() method.

```
protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed || Keyboard.GetState().IsKeyDown(Keys.Escape))
    {
        Exit();
    }
    // TODO: Add your update logic here

    UpdateDWindow(gameTime);
}
```

In the `LoadContent()` method; the `WindowFont` field used by the base class must be set, this is used by the library to draw text. Load any `SpriteFont` you want. You must also set the `MainWidget` field, this is the Widget that will represent the entire window. You also to have `LoadDWindow();` at the top.