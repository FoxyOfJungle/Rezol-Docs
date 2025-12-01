
## Getting started with Rezol - FAST <!-- {docsify-ignore} -->

This is the FAST version of the original [Getting Started](./pages/quick-start) guide. To learn how Rezol works, please follow the full tutorial.

</br></br>


## Create objDisplayManager object <!-- {docsify-ignore} -->

Make it **persistent**. It must always exist, otherwise the resolution is not adjusted.

Add it to the first room, before all other objects.

For each event, add this:

**CREATE:**
```gml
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
window.SetReferenceSize(96, 720);
window.SetOnResizeAction(function() {screenConfigs.Apply();});
```
**PRE-DRAW:**
```gml
screen.PreDraw();
```
**CLEAN-UP:**
```gml
screen.Destroy(); // clean the screen manager from memory (destroying surfaces etc)
window.Destroy(); // clean the window manager from memory
```
**ROOM START:**
```gml
screenConfigs.Apply();
```
**POST-DRAW:**
```
// You must draw it after everything (except GUI)!
screen.DrawInFullscreen(); // you can use a input surface too, or an array of surfaces ()
```

> To change a setting later, simply use the `REZOL` or `REZOL_WINDOW` macro. Example: `var _mouseWorld = REZOL.GetMouseWorld(0, 0);`

We recommend you using [RenderStack](https://github.com/FoxyOfJungle/RenderStack) if you're using my other libraries (Post-Processing FX, Crystal Lighting Engine, Transitions) or even a 3D renderer.



</br>

## Camera <!-- {docsify-ignore} -->

The camera is separate because it's part of the world. You can use your own camera. Rezol will simply calculate the appropriate size.

**Make the camera render to a viewport**

This is the code to set your camera to a viewport:

```gml
REZOL.SetViewCamera(0, camera);
```

**Create a Camera Scaler to resize your camera**

```gml
// Create Camera Scaler to resize our camera based on viewport size. You still need to update your actual camera size later.
camScaler = new Rezol_CameraScaler(0,,, true);
camScaler.SetScaleMatchMode(REZ_CAMERA_SCALE_MATCH_MODE.SHRINK);
```

**Step Event of your camera**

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

