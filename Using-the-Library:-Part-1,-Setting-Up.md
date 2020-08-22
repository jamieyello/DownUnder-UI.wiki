### Using the Library Tutorial
  * __Part 1: Setting Up__
  * [Part 2: Using Widgets and WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-2,-Using-Widgets-and-WidgetBehaviors)
  * [Part 3: Creating WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-3,-Creating-WidgetBehaviors)

> __Note:__ This tutorial assumes you have knowledge of how to use the MonoGame framework.

Currently DownUnder.UI just supports Windows. To create a new project, use the "MonoGame Windows Project" as the starting template.

![New Project](https://raw.githubusercontent.com/jamieyello/DownUnder-UI/master/Images/create_new_project_window.png)

First, you will need to create a reference to the DownUnder.dll file you can download manually. In your solution explorer; right click on References => Add Reference... => Browse => Select DownUnder.dll. In the future, there will be a NuGet package that will streamline this.

In the future templates will be provided, or rather usage will be made less invasive. Until then the existing MonoGame template just needs to be modified slightly.   

> You will need to have MonoGame Extended installed as well.

## Starting Template
```
using DownUnder.UI;
using DownUnder.UI.Widgets;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;

namespace Game1
{
    /// <summary>
    /// This is the main type for your game.
    /// </summary>
    public class Game1 : DWindow
    {
        SpriteBatch spriteBatch;

        public Game1(DWindow parent = null) : base(parent)
        {
            Content.RootDirectory = "Content";
        }

        /// <summary>
        /// Allows the game to perform any initialization it needs to before starting to run.
        /// This is where it can query for any required services and load any non-graphic
        /// related content.  Calling base.Initialize will enumerate through any components
        /// and initialize them as well.
        /// </summary>
        protected override void Initialize()
        {
            // TODO: Add your initialization logic here

            base.Initialize();
        }

        /// <summary>
        /// LoadContent will be called once per game and is the place to load
        /// all of your content.
        /// </summary>
        protected override void LoadContent()
        {
            // Load the base DWindow's resources.
            LoadDWindow();

            // Set the base DWindow's default font.
            WindowFont = Content.Load<SpriteFont>("my_font");

            // Create the main Widget
            MainWidget = new Widget();

            // Give your UI the standard behaviors for a desktop environment.
            MainWidget.GroupBehaviors.AddPolicy(GroupBehaviorCollection.StandardPC);

            // Create a new SpriteBatch, which can be used to draw textures.
            spriteBatch = new SpriteBatch(GraphicsDevice);

            // TODO: use this.Content to load your game content here
        }

        /// <summary>
        /// UnloadContent will be called once per game and is the place to unload
        /// game-specific content.
        /// </summary>
        protected override void UnloadContent()
        {
            // TODO: Unload any non ContentManager content here
        }

        /// <summary>
        /// Allows the game to run logic such as updating the world,
        /// checking for collisions, gathering input, and playing audio.
        /// </summary>
        /// <param name="gameTime">Provides a snapshot of timing values.</param>
        protected override void Update(GameTime gameTime)
        {
            if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed || Keyboard.GetState().IsKeyDown(Keys.Escape))
                Exit();

            // TODO: Add your update logic here

            UpdateDWindow(gameTime);
        }

        /// <summary>
        /// This is called when the game should draw itself.
        /// </summary>
        /// <param name="gameTime">Provides a snapshot of timing values.</param>
        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.CornflowerBlue);

            // TODO: Add your drawing code here

            DrawDWindow(gameTime);
        }
    }
}
```

## Using in an Existing Project

If you want to use DownUnder.UI in an existing project, you can do the following. Otherwise, you can [use the template](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-1,-Setting-Up#starting-template) to start a new one from scratch.  

Use the following references.

```
using DownUnder.UI;
using DownUnder.UI.Widgets;
```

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

In the `LoadContent()` method; the `WindowFont` field used by the base class must be set, this is used by the library to draw text. Load any `SpriteFont` you want. You must also set the `MainWidget` field, this is the Widget that will represent the entire window. You also need to have `LoadDWindow();` at the top.   

Note that after creating your main widget, you should give it the `StandardPC` `GroupBehaviorCollection` to give your previously bare-bones UI some default behaviors such as scrollbars.

```
protected override void LoadContent()
{
    LoadDWindow();
    WindowFont = Content.Load<SpriteFont>("my_font");
    MainWidget = new Widget();

    // Give your UI the standard behaviors for a desktop environment.
    MainWidget.GroupBehaviors.AddPolicy(GroupBehaviorCollection.StandardPC);

    // Create a new SpriteBatch, which can be used to draw textures.
    spriteBatch = new SpriteBatch(GraphicsDevice);

    // TODO: use this.Content to load your game content here
}
```