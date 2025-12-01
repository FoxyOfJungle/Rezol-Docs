
![Rezol](./images/Rezol_Logo.png ":no-zoom")

<center>Everything about making your game look better, scale correctly and much more.</center>
<center>Developed and maintained by Mozart Junior (@foxyofjungle).</center>

<p align="center">
    Get it on: <a href="https://foxyofjungle.itch.io/rezol">Itch.io</a>
</p>

## Introduction

Rezol, in short, handles everything related to how your game displays on your monitor.

With Rezol, your game will look more professional and polished, effortlessly, thanks to intelligent systems capable of managing resolution scaling, including cameras, GUI, viewports (including full split-screen functionality), window functionality, and rendering surfaces.  

There's also native and optimized HDR support, enabling native support for Bloom effects and others. Rezol's unique feature is that you can configure everything your way, and there are options for every possible game type.

There are also world-to-screen and vice-versa conversion functions that allow you to display text and icons more optimally. Includes unique features like adaptive render resolution and others, see the list below.

This documentation teaches from basic to advanced, in a simple way. Everything you need to know is explained here (and Feather).


## Features

<div id="custom-lists-page">

- Very easy to setup;
    - Almost plug-and-play!
    - It doesn't affect how you made your game, everything will work normally;
    - Easy to replace your current resolution code;
- Highly customizable and modular, you have control over literally everything!
    - Change each thing independently;
    - Pixel-Art and High Resolution games support;
- Pixel-perfect mode;
    - Supports pixel-perfect zoom with no weird distortions!
    - Smooth pixel camera movement even at low resolutions (with correct split-screen support);
    - For UI and individual cameras;
    - Presets, for easy setup (optional);
- 2D and 3D games support;
    - Carefully designed to work in all situations;
    - Pixel-perfect 3D rendering is also possible;
- Any Resolution!
    - Any design resolution you choose will do, no more indecision;
    - There are reference sizes for UI, Rendering and Camera.
    - Ultra-wide screens compatible;
    - Includes a nice preset list of the most common resolutions;
- Black Bars? You decide!
    - Many drawing scale modes:
    - Stretch;
    - Keep Aspect Ratio;
    - Keep Aspect Ratio Integer (Pixel-Art perfect scaling);
    - None;
- Multiple monitor/display support;
    - Set the primary monitor for your game window;
    - Auto detects the monitor where the game is;
    - Everything works on the other monitors as if it were the main one, without having to return to the main one every time you change resolution or toggle fullscreen;
    - Supports monitors of different resolutions and orientation;
- Get Monitor list;
    - Gets the monitors name and id, which can be useful for display selection menu in your game;
    - Frame Skip;
    - Set how many frames to skip, which allows you to optimize the game in certain conditions;
    - This may be more useful for non-touch games and wallpapers;
- Split-screen support;
    - Carefully designed to work with split-screen games;
    - 1 - 8 viewports supported;
    - It has a function to obtain the drawing rectangle struct in GUI-space relative to each viewport, facilitating UI drawing for your game;
    - Presets (optional):
    - Single screen, Horizontal, Vertical, Three, Four, Eight and more;
    Or define your views using your own code;
    - Get surface from each view;
    - Margin/padding;
- Camera Scaler;
    - Constructor that helps you scale your own camera correctly (2D and 3D);
    - Allows you to have cameras of different sizes (or not) in different rooms as well;
    - There are several scaling modes:
    - Scale with view;
    - Match mode:
    - Width or Height (with natural scaling);
    - Expand;
    - Shrink;
    - Stretch;
    - Also compatible with Kam (my in progress gameplay Camera library);
- GUI/UI Scaler:
    - Many scaling modes:
    - 1:1 pixel-scale;
    - Scale with screen;
    - Match mode:
    - Width or Height (with natural scaling);
    - Expand;
    - Shrink;
    - Stretch;
    - Physical size (Experimental);
    - Units: Centimeters, Millimeters, Inches, Points and more.
    - DPI;
    - Scale UI based on display DPI;
- GUI Margins;
    - Calculates UI margins if you use the maintain aspect ratio option, which helps if you want to draw custom things (like a videogame frame);
- Compatible with existing UI libraries;
- Compatible with GameMaker's built-in "UI Layers" functionality;
- Smart;
    - Manages calculation of GUI, GUI Margins, Viewports, Surfaces, Drawing, Camera and Window;
    - You have the freedom to decide whether you want Rezol to calculate something or not;
    - Updating a configuration is reflected instantly, without needing to call additional update functions;
    - You can update any setting in any room, anytime!
    - Dynamic resolution and orientation at any time (auto-detect);
    - Reduces GPU usage when minimizing the game;
    - 🌱 This contributes to the environment, with less energy consumption.
    - Limits render resolution to the maximum that consoles allow, so as not to lose performance by accident;
- HDR (High Dynamic Range) support;
    - This allows the "application_surface" to be HDR;
    - Which also allows compatibility with Post-Processing FX
    - This allows you to make specific pixels glow with Bloom easily (in both 2D and 3D), without the need of an extra emission pass;
- Filters;
    - They improve the image scale when you resize the window or have different sized displays;
    - Pixel-art beautify shaders;
    - 2D: Casey Muratori;
    - 3D: t3ssel8r;
- Adaptive Render Resolution support (EXCLUSIVE FEATURE!);
    - Automatically adjusts rendering resolution depending on your game's FPS, improving game performance;
    - Define the FPS tolerance, threshold and others;
    - etects FPS spikes and ignores them, maintaining a smooth resolution transition;
    - Optional;
- Room/World to Screen/GUI > Screen/GUI to Room/World convertion;
    - Convert coordinates from world-space to screen-space and vice-versa. Works in both 2D and 3D, with camera rotation, zoom, scale, etc. It's possible to use GUI and Window coordinates.
    - This is useful for drawing HP of players in the Room in the GUI, for example;
- Screen ray casting function;
    - Allows you to project a vector with position and direction at the mouse position, useful for ray casting in 3D (grabbing objects with the mouse, interaction, etc.);
    - This doesn't check for collision! It's just the ray.
- All built-in functions work;
    - You can still use all GameMaker's mouse and GUI functions and they will work normally;
    - This ensures compatibility with your existing code;
- Extra mouse functions:
    - Get mouse position in view-space;
    - All mouse functions support multi-touch!
- Custom aspect ratio (optional);
    - UI and Camera;
- Supports 16k render resolution;
    - It also prevents errors if the monitor native resolution is higher than this;
- Window Class;
    - Allows you to manipulate the game window;
    - 🔥 Window modes:
    - Windowed,
    - Windowed Maximized,
    - Windowed Fullscreen (borderless),
    - Allows you to alt-tab without minimizing/freezing the game;
    - Extended Fullscreen (multiple displays),
    - Exclusive Fullscreen;
    - Execute a function when minimizing and maximizing;
    - Useful for pausing the game, audio, rendering, or playing cool sounds!
    - Window resizing prevents weird black pixels;
    - This is not the same as freezing when resizing.
    - Extra window commands (extension):
    - Toggle resizing;
    - Set top most;
    - Set active;
    - Buttons;
    - Check if a button is pressed;
    - Toggle a button to prevent from being clicked;
    - Toggle a button action;
    - This is useful for displaying a message instead of closing the application instantly;
- vSync support;
- MSAA (antialiasing) support;
- High Performance;
    - Smart resolution calculation: It doesn't calculate everything just by changing a single setting. Only executes  - calculations when necessary, using bitmask.
    - Zero overhead on unused features;
    - ~0.02ms of the frame time! (tested with 60 FPS - total 16.6ms, VM);
- Cross-platform;
    - Desktop (Windows, Mac, Linux);
    - Mobile (Android, iOS);
    - Browser (HTML5 - yes :), GX.Games/WASM);
    - TVs (Android, tvOS);
    - Consoles (Xbox, Playstation, Nintendo Switch 1 & 2, Steam Deck);
- Debug UI (optional);
    - Test settings in real time!
- Free updates and individual customer support;

</div>


## FAQ

### What platforms does Rezol support?
Everything. Rezol was developed to be supported on all platforms currently available in GameMaker.

### Is it difficult to import into an existing project?
No, the Quick Start guide session demonstrates how simple and worthwhile the process is. All you need to do is import the .yymps file, create a manager object and configure. Please read this documentation, this way it will be even simpler to implement. If in doubt, ask on our Discord server.

### What is the performance?
Rezol is designed to use the maximum performance that GameMaker runtime can offer.

### Where do I see the Release Notes?
The file is available in every Rezol example project. There is also a copy on the store page. Note that the .yymps package file does not include the Release Notes.

### How can I contribute?
You can make suggestions on our <a href="https://discord.gg/4azKEdMNze" target="_blank">Discord</a>. If you want to support my work, you can do so through [Ko-fi](https://ko-fi.com/foxyofjungle), [Patreon](https://www.patreon.com/foxyofjungle), or by <a href="https://foxyofjungle.itch.io/" target="_blank">purchasing other assets</a>. We kindly thank you! :)

### Who created Rezol?
Rezol was made and is maintained by [Mozart Junior](https://x.com/foxyofjungle), indie proactive game developer, programmer and tech artist. Using the engine since 2012. He has released some [small games](https://gx.games/pt-br/studios/e4a32324-c32a-47b4-a5e6-98ff8be15b5c/) and [open-source projects](https://github.com/FoxyOfJungle) and has won some game jams. He understands how every piece of the GameMaker engine works and has done a lot of work with it. He also loves music and animals, especially felines.

## Help

If you have any questions about how to implement Rezol in your project, or want to report a bug, <a href="https://discord.gg/4azKEdMNze">join our Discord group by clicking here</a>. Be welcome!
