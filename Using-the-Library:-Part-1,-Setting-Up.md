### Using the Library Tutorial
  * __Part 1: Setting Up__
  * [Part 2: Using Widgets and WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-2,-Using-Widgets-and-WidgetBehaviors)
  * [Part 3: Creating WidgetBehaviors](https://github.com/jamieyello/DownUnder-UI/wiki/Using-the-Library:-Part-3,-Creating-WidgetBehaviors)

### Step 1: Clone the Release repo
Go to your repo folder (or anywhere you would like the framework to be stored). This is typically `C:\Users\<your name>\source\repos`. Using [`Git Bash`](https://gitforwindows.org/), right click and select "Git Bash here". Alternatively, open a git cmd prompt and type 

`cd  C:\Users\<my name>\source\repos`

Once you have a git cmd prompt open in your repos folder, type the following command.

`git clone -b stable https://github.com/jamieyello/DownUnder-UI`

> Note that this is the "stable" branch. If you wish to contribute and make commits, clone the master branch instead. The master branch undergoes daily commits and is not guaranteed to work at any given time.

### Step 2 (Option 1): Creating a Project

To start, you will need a MonoGame 3.8+ project. Any of the existing project templates will work. Add the project you cloned in step 1 as a shared project reference and copy the template below to your Game1.cs file. After installing [TextCopy](https://www.nuget.org/packages/TextCopy/) and [MonoGame.Extended](https://www.nuget.org/packages/MonoGame.Extended/) nuget packages, the framework will be set up and ready to use.

### Step 2 (Option 2): Implementing in an Existing Project

This library only works in MonoGame versions 3.8+. You will also need to make sure you have the [TextCopy](https://www.nuget.org/packages/TextCopy/) and [MonoGame.Extended](https://www.nuget.org/packages/MonoGame.Extended/) nuget packages installed, as well as adding the project you cloned in step one as a shared project reference. In your `Game1.cs`, you need to create a `DWindow` object

`DWindow dWindow;`

as a private field,
```
dWindow = new DWindow(_graphics, this);
dWindow.MainWidget.Behaviors.Add(new BorderFormat());
dWindow.MainWidget.Behaviors.GetFirst<BorderFormat>().Center = new Widget();
dWindow.MainWidget.Behaviors.GetFirst<BorderFormat>().TopBorder = CommonWidgets.WindowHandle(dWindow.MainWidget);
dWindow.MainWidget.Behaviors.GroupBehaviors.AddPolicy(GroupBehaviorCollection.Plasma);
```
in your `LoadContent()` method,

`dWindow.Update(gameTime);`

in your Update() method, and

`dWindow.Draw(_spriteBatch, gameTime);`

To your `Draw()` method. You should now have a black screen in your game window. Example code below

### Game1 Template
```
using DownUnder.UI;
using DownUnder.UI.Widgets;
using DownUnder.UI.Widgets.Behaviors.Format;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;

namespace DownUnderTesting
{
    public class Game1 : Game
    {
        private GraphicsDeviceManager _graphics;
        private SpriteBatch _spriteBatch;
        private DWindow dWindow;

        public Game1()
        {
            _graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
            IsMouseVisible = true;
            Window.IsBorderless = true;
        }

        protected override void Initialize()
        {
            // TODO: Add your initialization logic here
            _spriteBatch = new SpriteBatch(GraphicsDevice);

            base.Initialize();
        }

        protected override void LoadContent()
        {
            _spriteBatch = new SpriteBatch(GraphicsDevice);

            // TODO: use this.Content to load your game content here
            dWindow = new DWindow(_graphics, this);
            dWindow.MainWidget.Behaviors.Add(new BorderFormat());
            dWindow.MainWidget.Behaviors.GetFirst<BorderFormat>().Center = new Widget();
            dWindow.MainWidget.Behaviors.GetFirst<BorderFormat>().TopBorder = CommonWidgets.WindowHandle(dWindow.MainWidget);

            // Give your UI the standard behaviors for a desktop environment.
            dWindow.MainWidget.Behaviors.GroupBehaviors.AddPolicy(GroupBehaviorCollection.Plasma);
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
            dWindow.Draw(_spriteBatch, gameTime);

            base.Draw(gameTime);
        }
    }
}
```