
## Solving common issues <!-- {docsify-ignore} -->

Here are listed common issues (not bugs) that you may experience while dealing with Rezol.

</br>

<div id="custom-lists-page">



## 1. application_surface doesn't exist

By default, Rezol disables the `application_surface` (completely), because Rezol creates its own surfaces for the viewports, allowing for greater control.

This means that this surface does NOT exist throughout the game (you can change this in the Rezol configuration script - though, enabling the application_surface wouldn't make a difference either, because Rezol will always use its own surfaces. This means that the application_surface would always be black - since nothing is being rendered there).

But generally, I recommend that if you are accessing the application_surface in the Draw event, simply use `surface_get_target()` instead (even if that weren't the case, it's still best practice).

Alternatively, you can access the viewport surface directly if you prefer:
```
// Get surface from viewport 0
var _surface = REZOL.GetViewSurface(0); // or view_current, if on Draw event
```

</br></br></br>



## 2. Saving/loading settings from screen and window

While `Rezol_ScreenConfigs` is a struct (and it is only for Rezol_ScreenManager), we recommend that you do NOT save and load this struct. Instead, use YOUR own settings struct in your game, because if we change something, it would break your game when loading, for example, if a variable is no longer present.

There are two ways to solve this:

```gml
// This is your game settings
global.gameSettings = {
	video : {
		vSync : true
	},
	graphics : {
		renderResolution : 1
	}
};
```

### A) Use the methods directly (recommended)

For example, you have a button in your game's settings that changes vSync:
```gml
button.getter = function() {
    return global.gameSettings.video.vSync;
}

button.onClick = function() {
    global.gameSettings.video.vSync = button.enabled;
    screenConfigs.SetVsyncEnable(button.enabled);
}
```
```gml
// -------------------------------------------
// Saving your settings
var _buff = buffer_create(0, buffer_grow, 1);
buffer_write(_buff, buffer_text, json_stringify(global.gameSettings, true));
buffer_delete(_buff);

// -------------------------------------------
// Loading settings and updating Rezol configs
var _buff = buffer_load("settings.json");
global.gameSettings = json_parse(buffer_read(_buff, buffer_text));
buffer_delete(_buff);

// update your game settings
// < do something >

// update display stuff
var _configs = REZOL.GetConfigs();
_configs.isVsyncEnabled = global.gameSettings.video.vSync;
_configs.renderResolution = global.gameSettings.graphics.renderResolution;
_configs.Apply();
```

### B) Using `.SetBeforeUpdateAction() from Rezol_ScreenManager`:

This method involves updating Rezol's config struct whenever the configurations are applied with .Apply().

```gml
// This will run before calculating:
screen.SetBeforeUpdateAction(function() {
	// update configs struct with your game settings
	screenConfigs.SetVsyncEnable(global.gameSettings.video.vSync);
	screenConfigs.SetRenderResolution(global.gameSettings.graphics.renderResolution);
});
```

In other words, if you update your struct in the game settings, to apply the settings you should call `screenConfigs.Apply()` to calculate everything;  

The problem with this method is that any setting you change causes everything to be recalculated at the same time, instead of just the specific setting.


</br></br></br>




## 3. Some (some) built-in functions replaced

Since Rezol handles drawing independently, some functions needed to be replaced with ours, so that you don't get incorrect results.  
There is a script called `__rezol_InternalFixes` that replaces the following internal GameMaker functions:
```
mouse_x
mouse_y
device_mouse_x
device_mouse_y
display_get_gui_width
display_get_gui_height
window_views_mouse_get_x
window_views_mouse_get_y
window_view_mouse_get_x
window_view_mouse_get_y
```

> NOTE: mouse_x and mouse_y does work with UI Layers.

> If you don't create the `Rezol_ScreenManager`, the values ​​will still be those of GameMaker and not Rezol.

**You don't need to worry about this;** all your existing code that uses these mouse functions will work correctly. I just thought it would be useful to mention this. Other than that, no other functions are touched.

But overall, try to use Rezol's functions as much as possible for better compatibility with the library (you don't need to replace existing functions in your code, this is just so you know).

</br></br></br>



## 4. Pausing the game by doing the screenshot method

In the .yyz project (of examples) there is an object called `objPause` that does exactly that.  

The idea is to use the `REZOL.SpriteCreateFromSurface()` or `REZOL.SpriteCreateFromView()` function.  





</div>

