
## Getting started with Rezol <!-- {docsify-ignore} -->

This page explains how to easily add Rezol to your game.
This quick-start guide requires a basic knowledge of GML and GameMaker. No shader knowledge is required.  
This is just an introduction, read the rest of the documentation for more details.  

Estimated setup time: 10 min or less.

> You can also see the project working in the .yyz example GM project directly.

> There is complete Feather documentation as well.

</br></br>


## Briefing <!-- {docsify-ignore} -->

This guide is divided into the following parts:

1 - Importing Rezol package into your game;  
2 - Create an object responsible for managing the game's resolution when necessary;  
2.1 - Understanding main classes/constructors;  
3 - Camera scaling;  
4 - Additional information;  

> In the end, you'll see that the code and configuration are quite simple, so this guide is here to teach you the basics so you don't get lost.

</br>


## 1. Importing Rezol package <!-- {docsify-ignore} -->

See [installation](./pages/installation.md) guide.

</br>


## 2. Create a Display Manager object <!-- {docsify-ignore} -->

First of all, **Rezol does nothing until you allow it**. So nothing in the game is touched until you create the first things. No managers are automatically created in scripts. No DLL calls. In other words, Rezol operates in its own bubble.  

While you can use GameMaker's native functions (including `window_`), we recommend that you **remove any other code that manages resolution in your project**, if it already exists. Rezol is already capable of handling EVERYTHING you can imagine, and keeping both might cause conflicts (any reason to keep both? depends on you ^^).

Third: you can still use the built-in mouse/display functions, for example display_get_gui_width and others, without any problems; this is to maintain compatibility with your existing code. However, Rezol has features that are not built-in, so you should use it directly. Though, overall, we recommend that if you use Rezol's functions for game development. 

Keep in mind with Rezol is that everything is object-oriented (OOP), meaning that each thing has a specific function and they may be connected together in some situations.

> Stay calm, there's no need to rush into learning. Just with this guide, you'll be up and running, and eventually you'll understand the functionalities :)  

**Let's start:**

You will need a **persistent** object responsible for managing the resolution and drawing throughout the entire game.  

This object must always exist, no matter what happens. We also recommend creating it before all the others to ensure correct resolution when drawing.  

![Quickstart](../images/QuickStart_0.png)

We call it objDisplayManager, but it could be any name.

### Add some events

You need to add the following events to the object for Rezol to work:  
Create, Clean-Up, Pre-Draw, Post-Draw, Room Start

![Quickstart](../images/QuickStart_Events.png)



</br>


## 2.1 Understanding Each Class <!-- {docsify-ignore} -->

In Rezol (library), there are 3 main constructors.

They are completely independent, meaning they operate separately and there is almost no interaction between them.  

> IMPORTANT: Never create constructor **A** and **B** more **than once at the same time**; they should be [singletons](https://en.wikipedia.org/wiki/Singleton_pattern). **C** can be created multiple times without any problem.

### A) Rezol_ScreenManager()

🫅 This is the main manager, the king of kings.  
Manipulates everything drawn *inside* the window: Resizing of GUI, GUI margins, canvas, viewports, viewport surfaces (aka "application_surface"), based on Configs. It also handles the drawing of the viewport surfaces (if you want).

> For world cameras, see item C.

![ScreenManagerClass](../images/ScreenManagerClass.png)


### B) Rezol_WindowManager()

🪟 Responsible for exclusively managing the window that contains the game, useful for all platforms, but mainly for Desktop.

![WindowManagerClass](../images/WindowManagerClass.png)


### C) Rezol_CameraScaler()

🎥 Its purpose is to calculate the appropriate size, aspect ratio (and others) for a 2D and 3D camera (orthographic and perspective - _although it's less useful in 3D_), based on the viewport size.  

![CameraScalerClass](../images/CameraScalerClass.png)

It DOESN'T touch the cameras themselves (in other words, it works in parallel), but it generates variables that you can use to resize your own camera yourself.  
Example:
```gml
myCam.width = camScaler.outWidth;
// or
camera_set_view_size(camScaler.outWidth, ...);
```
NOTE: This is useful for CAMERAS only, created with camera_create() OR/AND your camera struct, for example.  
TIP: Since this is independent, you can use the returned values to define the size of multiple camera references. Obviously, for split-screen games, additional ones, for each viewport, is recommended.


### ⚙️ Rezol_ScreenConfigs()

And there is a fourth component, which is part of `Rezol_ScreenManager`, which is `Rezol_ScreenConfigs`. On its own, it does nothing; it's just a struct.  

It's a struct containing only variables, that can be modified through methods, which allows it to tell the Screen Manager what to do. Example: `.SetGUIResolution()`  

You can create several different ones for specific purposes, but usually only one is needed, and you can update it according to your game settings (more info later).  

Whenever you want to edit a "screen setting" and/or apply, you will refer to it.



</br>

### Let's make it work!

We will talk about what to add to each event for our objDisplayManager object.

![GameImage](../images/LetsWork.png)




#### Create Event

This is all you need for the Create Event of our objDisplayManager:

```js
// Create screen resolution manager
screen = new Rezol_ScreenManager();
screen.SetHDREnable(true); // optional

// Create configs struct (all settings about screen are here)
screenConfigs = new Rezol_ScreenConfigs();
screenConfigs.SetViewsPreset(REZ_VIEWS.SINGLE); // define a single viewport

// Apply configs to the manager
// From now on, all modifications to the configs struct will be reflected in our `screen` manager.
screen.SetConfigs(screenConfigs);

// Create window manager
window = new Rezol_WindowManager();
window.SetReferenceSize(1280, 720);
window.SetOnResizeAction(function() {screenConfigs.Apply();});
window.SetScaleMode(REZ_WINDOW_SCALE_MODE.SCALE_WITH_SCREEN);
window.SetMode(REZ_WINDOW_MODE.WINDOWED);
```

It starts working from the moment the constructor is created, which means it can already function in the first room.

> NOTE: No matter the order in which you set the configs, everything happens in a deterministic order in the next frame.

> NOTE: Each function only calculates specific things and not everything at once. The calculation takes place within Rezol_ScreenManager and is not performed by the function itself.

> NOTE: While the Window Manager is optional, it is strongly recommended for advanced features (like changing monitor, maximize, etc).  
(It will also be useful for detecting if the window has changed size and if so, apply configs - REQUIRED FOR ALL PLATFORMS). But if you want, you can continue using the built-in `window_` functions of GameMaker (and apply configs manually when the window size changes).

> TIP: Once created, you can access the structs from them (Rezol_ScreenManager and Rezol_WindowManager) directly through `REZOL` and `REZOL_WINDOW` macros.  
Example: `var _mousePos = REZOL.GetMouseWorld(0, 0)`;


#### Pre-Draw

Add the code below to the object. This is essential for it to work, so you can actually see the game. This function is responsible for managing the surfaces of the viewports.

```gml
screen.PreDraw();
```

#### Clean-Up

Here we perform memory cleanup, for example, when the game is restarted. Rezol manages the memory it uses automatically, so you don't need to call this outside of this event.  
Add the code below:

```gml
screen.Destroy(); // clean the screen manager from memory (destroying surfaces etc)
window.Destroy(); // clean the window manager from memory
```

#### Room Start

This event is ideal for ensuring that each room adjusts the resolution correctly as soon as it starts. 

That being said, the Room Start event is where you can apply settings when the room starts, such as synchronizing with your game settings and things like that (this can also be done at any time):

```gml
screenConfigs.Apply();
```

TIP: You can also have different settings for each room, for example:

```gml
// Commons settings
screenConfigs.SetViewsPreset(REZ_VIEWS.SINGLE);
screenConfigs.SetCanvasScaleMode(REZ_CANVAS_SCALE_MODE.STRETCH);
screenConfigs.SetGUIResolution(1);
screenConfigs.SetRenderResolution(1);

// Settings based on room
switch(room) {
	case rmMenu:
		screenConfigs.PresetHighRes();
		screenConfigs.SetRenderReferenceSize(1280, 720);
		screenConfigs.SetRenderScaleMode(REZ_RENDER_SCALE_MODE.NONE);
		screenConfigs.SetGUIReferenceSize(1280, 720);
		break;
	
	case rmLevel1:
		coscreenConfigsnfigs.PresetPixelArt();
		screenConfigs.SetRenderReferenceSize(480, 270);
		screenConfigs.SetRenderScaleMode(REZ_RENDER_SCALE_MODE.PIXEL_PERFECT);
		screenConfigs.SetGUIReferenceSize(480, 270);
		break;
}
```

TIP: You can quickly access the Configs struct from another places/objects in this way:

```gml
var _screenConfigs = REZOL.GetConfigs(); // struct
_screenConfigs.SetRenderResolution(1);

// or just
objDisplayManager.screenConfigs.SetRenderResolution(1);
```

#### Post-Draw

This event is where we will draw the game image (a.k.a. the viewport surfaces).
Rezol makes it easy for you and already has a function that draws the viewport surfaces in their respective positions and sizes:

```gml
// You must draw it after everything (except GUI)!
screen.DrawInFullscreen();
```

That's already sufficient, but this function also optionally accepts a surface (or array of surfaces - for each viewport) as input! This is useful if you have post-processing, for example (like [PPFX](https://foxyofjungle.itch.io/post-processing-fx)). If that's the case, this would be the workflow:

```gml
// Get final GAME surfaces with contents from each view
// this is the RAW game image without any effect
var _surfView0 = screen.GetViewSurface(0);

// Render ppfx (without drawing)
// and update our surface variable for the surface with effects
_surfView0 = ppfxRenderer.DrawInFullscreen(_surfView0);

// Draw final
// You must draw REZOL after everything!
// (except GUI - since we're in Post-Draw event)!
screen.DrawInFullscreen(_surfView0); // or [_surfView0, _surfView1,...] for split-screen
```

> Just to clarify: always draw Rezol after anything else in the Post-Draw event. Unless you intentionally want to. Because if you draw on top of it, Rezol's filters (like the pixel-art upscaling one) wouldn't affect it.

Now we can visualize the game!  

> NOTE: Still using the room's default camera, but the following guide will explain how to adjust the resolution of your own camera. Don't worry if the camera is distorted for now, that's expected.

![GameImage](../images/GameImage.png)

> Tip: You can also draw things before drawing the surfaces! This can be useful if you use the canvas's "Maintain Aspect Ratio" scaling mode and want to draw some pattern, for example:

![RezolBackBuffer](../images/RezolBackBuffer.png)

We recommend you using [RenderStack](https://github.com/FoxyOfJungle/RenderStack) if you’re using my other libraries (Post-Processing FX, Crystal Lighting Engine, Transitions) or even a 3D renderer.

<!-- _More info:_ [Crystal_Shadow()](./pages/scripting/functions_list_core?id=crystal_shadow)  
## _More info:_ [Crystal_ShadowMesh()](./pages/scripting/functions_list_core?id=crystal_shadowmesh)  -->




</br></br>

## 3. Camera Scaling <!-- {docsify-ignore} -->

[Cameras](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Cameras_And_Display/Cameras_And_Viewports/Cameras_And_View_Ports.htm) are virtual objects that point to a location in the room. They have position, size and rotation. You are already familiar with them.  

> **Rezol will only be responsible for defining the correct initial size**, according to the defined viewport; you are responsible for programming your camera.

Below is an example of how to use `Rezol_CameraScaler` for viewport 0 (main):

**Create Event** of **objCamera**:
```gml
// Create your camera
// Can be a GM camera or your camera struct!
rawCamera = camera_create(); // or view_get_camera(viewport)

// Set initial viewport camera to our rawCamera
// This function also works with camera structs, but you need to ensure that there is a function called ".GetRawCamera()" inside it, which is defined in the REZOL_CFG_CAM_GET_RAW_CAM_FNAME macro configuration.
REZOL.SetViewCamera(viewport, rawCamera);

// Create Camera Scaler to resize our camera based on viewport size,
// You still need to update your actual camera size later (I'm doing this in the Step Event)
viewport = 0;
camScaler = new Rezol_CameraScaler(viewport,,, true);
camScaler.SetScaleMatchMode(REZ_CAMERA_SCALE_MATCH_MODE.SHRINK);
```

**Step Event:**
```gml
// Get initial reference size based on the camera scaler output
width = camScaler.outWidth;
height = camScaler.outHeight;
isPixelPerfect = camScaler.outIsPixelPerfect;

// YOUR camera code
var _zoom = 1;
var _camWidth = width * _zoom;
var _camHeight = height * _zoom;
var _camX = x;
var _camY = y;

if (isPixelPerfect) {
    _camX = floor(_camX);
    _camY = floor(_camY);
    _camWidth = floor(_camWidth);
    _camHeight = floor(_camHeight);
    if (_camWidth & 1 == 1) _camWidth++;
    if (_camHeight & 1 == 1) _camHeight++;
}

camera_set_view_size(rawCamera, _camWidth, _camHeight);
camera_set_view_pos(rawCamera, _camX-_camWidth*0.5, _camY-_camHeight*0.5);
```



</br></br>


## 4. Additional Information <!-- {docsify-ignore} -->

There are some VERY IMPORTANT tutorials you need to know while using Rezol, so we recommend that you read.

**DO NOT IGNORE THIS** (please :D).

- [Understanding Concepts](./pages/tutorials/concepts)

- [Troubleshooting](./pages/tutorials/troubleshooting)



</br>


## Conclusion <!-- {docsify-ignore} -->

You now have the basics to run Rezol in your game! :D

This guide aimed to help you understand the basics and get things working. To understand the concepts more precisely, see the tutorials and the rest of the documentation, as well as Feather in GameMaker.

There are **SO MANY more cool features** in Rezol, but you need to check the documentation.

Please read the rest of the documentation, everything is explained in detail.
