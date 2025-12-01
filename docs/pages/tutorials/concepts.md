
## Understanding Concepts <!-- {docsify-ignore} -->

These are the main concepts that will help you understand in practice what each thing is. This section may contain general information, but with a focus on its use with Rezol.  

Overall, **Rezol uses a large portion of the built-in features from GameMaker**, so you may already be aware of much of what's explained if you already use GameMaker.

This guide is mainly to help you understand how Rezol handles things. You may want to skip the Display explanation, but it's good to read. 

Remember that you can always test each thing using `rezol_debug_show()` - see [Debugging](./pages/tutorials/debugging) Tutorial.

The items are listed from the lowest to the highest tier.

</br>

## 1. Display

The display is the physical device that you can touch with your hands and that shows all the content in pixels that you interpret with your brain in image format.  

Displays can be found on: monitors, portable devices (cell phones, consoles - such as the Switch), TVs, and more.  

![DisplayDevices](./images/DisplayDevices.png)

They have different technologies, such as LCD, LED, OLED, AMOLED, but what really matters to us game developers is: **resolution** and **refresh rate**.  

**Pixel**

A pixel is a physical "micro light" that displays a RGB (red, green and blue) color. The variation in colors generated forms the image. The display is a grid made up of many of them, like tiles.

![PixelGrid](./images/PixelGrid.png)

If a monitor is 1920 x 1080, this means that physically there is a grid of 1920 columns of pixels and 1080 rows of pixels. There is no way a monitor can display more than that without interpolation. It's a physical limitation of the panel.

Common native display resolutions are: 3840 x 2160 (4K); 1920 x 1080 (1080p); 1280 x 720 (720p).

**PPI and DPI:**

You'll often hear these two terms around (not really Rezol-related): **PPI** and **DPI**. _Neither of two changes the number of physical pixels._

- PPI: Pixels Per Inch. This is the  pixel density (physical, depends on panel size).
- DPI: Operating system scaling factor (logical).

Imagine pixels are tiles.

- Resolution = total number of tiles (width multiplied by height).
- Wall size = panel size.
- PPI = how close (or spread out) the tiles are.

If you use the same 2 million tiles on a larger wall, they will be more spaced out > lower PPI.  
On a smaller wall, they will be closer together > higher PPI. But the number of tiles (pixels) doesn't change.

This image is a good example to demonstrate this:

![PPIDPI](./images/PPIDPI.png)

Note that even though the display is larger (27"), because it has a lower PPI (88), the pixels are large and spaced. And the other display, which is physically smaller (15.6") and has a higher PPI (188), has smaller pixels that are closer together.  

> This is just for your understanding. It's not so relevant when using Rezol. You only need to understand the native resolution thing.

Steam shows a [list of the most commonly used display native resolutions](https://store.steampowered.com/hwsurvey/Steam-Hardware-Software-Survey-Welcome-to-Steam) among gamers.


</br>


## 2. Window

The concept of a window depends on the operating system. Generally, it's a container that holds the content to be displayed from the game/application.

On Desktop, it's the window you're already familiar with, which you can move with the mouse and resize.  

![TheWindow](./images/TheWindow.png)

On the web, the window is the browser itself.  

On mobile and consoles, there's no such concept of window. In Rezol, the window is always the size of the display's native resolution.

![MobileDevice](./images/MobileDevice.png)

The window is the basis for all internal calculations of what will be displayed inside it later.  

The only way to control window behavior in Rezol is through the `Rezol_WindowManager` constructor or by using GameMaker's own native [window_](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Cameras_And_Display/The_Game_Window/The_Game_Window.htm) functions, if you prefer.


</br>

## 3. Canvas

The canvas is a virtual area (rectangle) that adjusts within the window according to the canvas's scale mode (`canvasScaleMode`). It serves as a reference for positioning the viewports .

![CanvasConcept](./images/CanvasConcept.png)

Rezol supports different scale modes: See [Constants](./pages/scripting/constants?id=rezol-enumerators).

![CanvasBehaviour](./images/CanvasBehaviour.gif)




</br>

## 4. Viewports

A viewport is a region (rectangle) for displaying your game's graphics. Each viewport necessarily has a view and projection matrix to determine how the content is displayed. That's why we use cameras to make our lives easier in GameMaker.  

If you want to make a single-player game, you just need a single viewport, and this viewport will naturally be the same size as the canvas. If you want to make a split-screen game, the viewports will be adjusted within the canvas area.

Rezol allows you to use presets as well (recommended) as define the viewports manually.

| Maintaining Aspect | Stretched |  
|---|---|  
|![CanvasConcept](./images/ViewportsConcept.png) | ![CanvasConcept](./images/ViewportsConcept2.png)   |  

To display a camera in a viewport, simply use `REZOL.SetViewCamera(viewport, camera)`. It supports cameras created with `camera_create()` or a struct containing the `.GetRawCamera()` function (you can configure the name in Rezol Settings script).  

![ViewportsPresets](./images/ViewportsPresets.gif)




</br>

## 5. Camera

The [camera](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Cameras_And_Display/Cameras_And_Viewports/Cameras_And_View_Ports.htm) is a point within the room that will be used to set how the room is displayed - typically with position, orientation, field of view and aspect ratio.

In 2D:

![CameraConcept](./images/CameraConcept.png)
_(Image from [GameMaker manual](https://manual.gamemaker.io/lts/en/GameMaker_Language/GML_Reference/Cameras_And_Display/Cameras_And_Viewports/Cameras_And_View_Ports.htm))_

In 3D:

| Camera | Camera visualization |  
|---|---|  
|![CameraConcept2](./images/CameraConcept2.png) | ![CameraConcept3](./images/CameraConcept3.png)   |  





</br>

## 6. Rendering

Rendering in the context of Rezol is the process of generating the final image of your game, which will be displayed in the viewport. This is done when GameMaker draws the graphics through the Draw events.

Each viewport has a surface with your game image (based on what the camera is seeing) drawn at the viewport's position.

Rezol allows you to adjust the rendering resolution, and this directly influences GPU performance (since it's the GPU that processes the pixels). 

The base resolution (width and height) is defined based on the Configs you choose.

Rezol allows you to define the individual resolution of each viewport if desired; simply use an array in `renderResolution`, instead of a number.

The resolution of the viewport surfaces is independent of the GUI, since the Draw event of every instance is only drawn on the viewport surfaces.  

| Full Resolution | 1/4 of Full Resolution |  
|---|---|  
|![RenderingFull](./images/RenderingFull.png) | ![RenderingQuarter](./images/RenderingQuarter.png)   |  


> TIP: You also have control if you want to manually draw the viewport's surface, but we don't recommend it as it will affect the mouse position in the room. Instead, You could customize the viewport position and size and draw the surface within the viewport region itself. 


</br>

## 7. Drawing

In Rezol, drawing is done by drawing surfaces that already have content rendered on the screen.

This is done when you call `.DrawInFullscreen()`. or `draw_surface(0, 0, REZOL.GetViewSurface(0));`.

At this stage, Rezol also applies filters to improve scaling on different devices (optional - only when using .DrawInFullscreen()).

Rezol should always be responsible for drawing the final image, after everything else, including post-processing, lighting systems, transitions, etc., unless you want to draw the transitions in the GUI event.





</br>

## 8. GUI

The [GUI](https://manual.gamemaker.io/beta/en/The_Asset_Editors/Object_Properties/Draw_Events.htm) is a drawing event located above the Rezol drawing event (Post-Draw), responsible for drawing UI and UI Layers.

Rezol uses the same standard GameMaker GUI that you are already familiar with, through the Draw GUI event (Normal, Begin and End).

Either Rezol doesn't use surfaces in this event, so everything works as usual.



</r>

## 9. Room

The [room](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Room_Properties/Room_Properties.htm) size has virtually NO influence on Rezol.  

In other words, the world-space resolution is based on the camera size, not the room size. The room size in GameMaker's room editor serves only as a reference size for level design and does NOT affect screen calculations in any way. Rezol doesn't even touch on that.



