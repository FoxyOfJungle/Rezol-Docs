
## Choosing the right resolution <!-- {docsify-ignore} -->

Choosing the correct resolution for your game might seem scary, but that's what Rezol is for – you just need to select a few numbers and Rezol does all the calculations for you.

To choose the best resolution, you should ask yourself: Will my sprites look good at the resolution I've chosen (for 2D games)? Sometimes it may be necessary to design your sprites for the chosen resolution to avoid them looking too small or too big! Your favorite artist is a master at this.

Rezol's role will be to ensure that any resolution you have chosen displays perfectly on the screen.  


</br>

### 1. Reference Sizes

Reference sizes are the target dimensions you want the display to use when showing your game most of the time.

Since each display can have different shapes, sizes and orientation, Rezol will do its best to adjust this chosen resolution based on the Configs you select.

This means cutting or expanding the reference size, but of course, it's possible to configure Rezol to always display the same size, maintaining aspect (or not), even if that means adding black bars. You decide.

You only need to define two things (and this is individual for each project):

**a) Design/reference size for your game world-space camera;**  

**b) Design/reference size for your screen-space UI;**  

> This value is in pixels. The scaling behavior of the viewport surface will depend on the "Render Scale Mode" (`renderScaleMode`).

> Just to be clear, Rezol will handle **any numbers you choose**, but these numbers are simply best practices.

To define this, use the two functions:

```gml
// Game rendering
screenConfigs.SetRenderReferenceSize(width, height);
// UI
screenConfigs.SetGUIReferenceSize(width, height);
```
These values ​​can be changed whenever you want, anywhere in the game.



</br>

### 2. For 2D games:

You first decide:  
Is the game pixel-art (like _"Undertale"_) or high-resolution (like _"Five Nights at Freddy's"_)?

Pixel art games typically have low camera resolution, and often these are the best resolutions for these games:
- a) 480 x 270
- b) 320 x 180
- c) 640 x 360

High-resolution games typically have high camera resolutions:
- a) 1920 x 1080 (1080p)
- b) 1280 x 720 (720p)
- c) 3840 x 2160 (4K)

Rezol has a large list of resolution presets that you can choose from, which should help you. Simply type "`REZ_RES.WIDTH_`" or "`REZ_RES.HEIGHT_`" and the autocomplete will help you.

```gml
screenConfigs.SetRenderReferenceSize(REZ_RES.WIDTH_PIXELART_270P, REZ_RES.HEIGHT_PIXELART_270P);
```
----

For pixel-perfect enthusiasts, Rezol has a pixel-perfect mode (renderScaleMode).

![Pixel-Perfect](./images/Pixel-Perfect.gif)

As you can see, there's also support for Smooth Pixel Camera Movement. Obviously, if the game isn't pixel-art, you won't want to enable this setting.  

To make your life easier, Rezol has presets for pixel-art and HD games.:

**For pixel-art:**

`screenConfigs.PresetPixelArt(is2DGame);`

This will do this:

```gml
isPixelPerfect = true;
isPixelSmoothMovementEnabled = true;
renderResolution = 1;
renderScaleMode = REZ_RENDER_SCALE_MODE.PIXEL_PERFECT;
drawingFilter = _is2DGame ? REZ_DRAW_FILTER.PIXELART_2D : REZ_DRAW_FILTER.PIXELART_3D;
```


**For high-res games:**

`screenConfigs.PresetHighRes();`

This will do this:

```gml
isPixelPerfect = false;
isPixelSmoothMovementEnabled = false;
renderScaleMode = REZ_RENDER_SCALE_MODE.NONE;
drawingFilter = REZ_DRAW_FILTER.NONE;
```

> You can, of course, override these same settings right after calling the preset function. This is just for convenience.

> Always use `.Set*` methods instead of defining the variable directly, unless you want to do all calculations after that by calling .Apply();





</br>

### For 3D games:

For 3D games, choosing the Render Scale Mode to "None" is sufficient, as the resolution will be the same as the window resolution multiplied by the renderResolution. And nowadays, renderResolution is used to adjust the image quality of the game; it's a value from 0 to 1, which can be interpreted as 0 to 100% if multiplied by 100 in the UI.

You can also choose to create 3D pixel-art games; simply change the Render Scale Mode to Pixel-Perfect like shown above. The reference width and height will also be used as a basis as well, in this case.


</br>

## Conclusion: <!-- {docsify-ignore} -->

I recommend you experimenting with different configs using the [Debug UI](./pages/tutorials/debugging), so you can decide what's best for your game in real time!





