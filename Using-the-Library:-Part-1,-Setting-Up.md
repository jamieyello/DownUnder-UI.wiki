### Using the Library Tutorial
  * __Part 1: Setting Up__
  * [Part 2: Using Widgets and WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-2,-Using-Widgets-and-WidgetBehaviors)
  * [Part 3: Creating WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-3,-Creating-WidgetBehaviors)

> **NOTICE:** DownUnder does not have an official method of distribution as of yet. To use in your own library, you can add the repository as a shared project reference in your solution. You will need to install the nuget packages it uses manually as well. The necessary nuget packages are "TextCopy" and "MonoGame.Extended".

### Creating a Project

To start, you will need a MonoGame 3.8+ project. Any of the existing project templates will work. Add this project as a shared project reference and copy the template below to your Game1.cs file. After installing [TextCopy](https://www.nuget.org/packages/TextCopy/) and [MonoGame.Extended](https://www.nuget.org/packages/MonoGame.Extended/) nuget packages, the framework will be set up and ready to use.

### Implementing in an Existing Project

This library only works in MonoGame versions 3.8+. You will also need to make sure you have the [TextCopy](https://www.nuget.org/packages/TextCopy/) and [MonoGame.Extended](https://www.nuget.org/packages/MonoGame.Extended/) nuget packages installed, as well as adding this project as a shared project reference. In your `Game1.cs`, you need to create a `DWindow` object

`DWindow dWindow;`

as a private field, add

`dWindow = new DWindow(GraphicsDevice, this);`

in your `LoadContent()` method,

`dWindow.Update(gameTime);`

in your Update() method, and

`dWindow.Draw(gameTime);`

To your `Draw()` method. You should now have a black screen in your game window. Example code below

### Game1 Template
```
using DownUnder.UI;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;

namespace MyNameSpace
{
    public class Game1 : Game
    {
        private GraphicsDeviceManager _graphics;
        private SpriteBatch _spriteBatch;
        DWindow dWindow;

        public Game1()
        {
            _graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
            IsMouseVisible = true;
        }

        protected override void Initialize()
        {
            // TODO: Add your initialization logic here

            base.Initialize();
        }

        protected override void LoadContent()
        {
            _spriteBatch = new SpriteBatch(GraphicsDevice);

            dWindow = new DWindow(GraphicsDevice, this);

            // DWindows need a spritefont to draw text
            dWindow.WindowFont = Content.Load<SpriteFont>("my_font");

            // TODO: use this.Content to load your game content here
            
        }

        protected override void Update(GameTime gameTime)
        {
            if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed || Keyboard.GetState().IsKeyDown(Keys.Escape))
                Exit();

            // TODO: Add your update logic here

            dWindow.Update(gameTime);

            base.Update(gameTime);
        }

        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.CornflowerBlue);

            // TODO: Add your drawing code here

            dWindow.Draw(gameTime);

            base.Draw(gameTime);
        }
    }
}
```