
You don't need to memorize the information below, during the use of Rezol, Feather itself displays this as well. It is for informational purposes only.

Overall, there's no need to panic about so many options; you can test them in real time to find out what best suits your game! Furthermore, Rezol comes pre-configured with default values ​​and also includes presets.

## Rezol Enumerators <!-- {docsify-ignore} -->

### Screen Manager Class

This is used in `Rezol_ScreenManager()` only.

```gml
// Canvas
enum REZ_CANVAS_SCALE_MODE {
	NONE, // Draw with no scale (1:1 pixel scale).
	STRETCH, // Draw stretched to the window (RECOMMENDED).
	KEEP_ASPECT, // Draw keeping aspect ratio to fit inside the screen (cause black bars).
	KEEP_ASPECT_INTEGER, // Draw keeping aspect ratio to fit inside the screen, but integer scaling. Useful for pixel-art (if you want it to always scale at 1x, 2x, 3x, etc).
}

// Views
enum REZ_VIEWS {
	NONE, // Don't touch viewports
	CUSTOM, // Uses the custom function
	SINGLE, // Single full size view (useful for single player).
	HORIZONTAL,
	VERTICAL,
	TWO_SMALL,
	THREE,
	THREE_TOP_FULL,
	THREE_DOWN_FULL,
	THREE_LEFT_FULL,
	THREE_RIGHT_FULL,
	FOUR,
	EIGHT,
	EIGHT_AROUND
}

// GUI/UI
enum REZ_GUI_SCALE_MODE {
	NONE, // GUI size = Window size (1:1).
	STRETCH_FIXED, // UI size = reference size.
	SCALE_WITH_SCREEN, // Use reference size, scale with window + match mode, using aspect ratio.
	PHYSICAL_SIZE, // Use display DPI (from main display only) and Base DPI for scaling.
}
enum REZ_GUI_SCALE_MATCH_MODE { // (only works when REZ_GUI_SCALE_MODE is SCALE_WITH_SCREEN)
	WIDTH_OR_HEIGHT, // UI will smoothly scale based on reference width or height, where the "match value" is between the two.
	EXPAND, // Expand the UI size either horizontally or vertically, so the size of the UI will never be smaller than the reference.
	SHRINK // Crop the UI size horizontally or vertically, so the size of the UI will never be larger than the reference.
}
enum REZ_GUI_SCALE_PHYSICAL_UNIT {
	CENTIMETERS, // 1/100 of a meter.
	MILLIMETERS, // 1/10 of a centimeter, and 1/1000 of a meter.
	INCHES, // 1/1.
	POINTS, // 1/12 of a pica, and 1/72 of an inch.
	PICAS // 1/6 of an inch.
}

// Rendering ("application_surface")
enum REZ_RENDER_SCALE_MODE {
	NONE, // Surface size = viewport size. Aka High Resolution (Useful for 3D and 2D).
	STRETCH_FIXED, // Surface size = reference size.
	PIXEL_PERFECT, // Surface size = camera/reference size (2D) or reference size (3D).
}
enum REZ_RENDER_MSAA {
	NONE = 0, // No multi sampling anti-aliasing will be used.
	X2 = 2, // 2x+ multi sampling anti-aliasing (increases VRAM usage!).
	X4 = 4,
	X8 = 8
}

// Drawing
enum REZ_DRAW_FILTER {
	NONE, // No shader will be applied to the final image.
	PIXELART_2D, // It's an anti-aliasing method for 2D pixel-art. Also called "pixel-art upscaling".
	PIXELART_3D //It's an anti-aliasing method for 3D pixel-art.
}
```


### Camera Scaler Class

This is used in Rezol_CameraScaler() only.

```gml
// Cameras
// How the camera size will behave,
enum REZ_CAMERA_SCALE_MODE {
	NONE, // No scale (1:1 pixel size).
	SCALE_WITH_VIEW, // scale with view, using reference size
	STRETCH_FIXED // Camera size = reference size.
}

// How the camera will scale (if you're using SCALE_WITH_VIEW only)
enum REZ_CAMERA_SCALE_MATCH_MODE {
	WIDTH_OR_HEIGHT, // smoothly scale based on width or height
	EXPAND, // Expand the camera size either horizontally or vertically, so the size of the camera will never be smaller than the reference.
	SHRINK // Crop the camera size horizontally or vertically, so the size of the camera will never be larger than the reference.
}
```


### Window Manager Class

This is used in `Rezol_WindowManager()` only.

```gml
// Used in .SetWindowMode()
enum REZ_WINDOW_MODE {
	NONE, // Don't touch the window
	WINDOWED,
	WINDOWED_MAXIMIZED,
	WINDOWED_FULLSCREEN, // Borderless fullscreen.
	WINDOWED_EXTENDED_FULLSCREEN, // Borderless fake fullscreen window.
	EXCLUSIVE_FULLSCREEN, // Hardware-priority fullscreen.
	MINIMIZE
}
// Used in .SetWindowScaleMode()
enum REZ_WINDOW_SCALE_MODE {
	NONE, // Window size = reference size.
	SCALE_WITH_SCREEN // Will adjust the window size based on display size.
}
// Used in button functions
enum REZ_WINDOW_BUTTON {
	MINIMIZE,
	MAXIMIZE,
	RESTORE,
	CLOSE
}
```

