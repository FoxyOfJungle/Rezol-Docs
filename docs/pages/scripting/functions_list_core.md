
## Rezol Core Functions List <!-- {docsify-ignore} -->

Below are listed all core Constructors and their methods available in Rezol.  
Although the topics are separate, they are all linked in some way.

> Note: All content here is also available offline using GameMaker's Feather.

<br>

<div id="custom-lists-page">

Rezol_ScreenManager
- GENERAL  
.Destroy  
.SetConfigs  
.SpriteCreateFromSurface  
.SpriteCreateFromView  
- SETTERS  
.SetBeforeUpdateAction  
.SetAfterUpdateAction  
.SetViewCamera  
.SetHDREnable  
.SetRenderEnable  
.SetDrawEnable  
- GETTERS  
.GetConfigs  
.GetCanvasRect  
.GetViewsActiveCount  
.GetViewSurface  
.GetViewCameraObject  
.GetViewGUIRect  
.GetGUIMargins  
.GetGUIWidth  
.GetGUIHeight  
.ScreenToRay  
.ScreenToWorld  
.WorldToScreen  
.GetMouseScreenRay  
.GetMouseWorld  
.GetMouseViewIndex  
.GetMouseView  
.GetMouseCanvas  
.GetRenderTextureFormat  
.IsViewEnabled  
- DRAWING  
.PreDraw  
.DrawViewSurface  
.DrawInFullscreen  

</br>


Rezol_WindowManager

- GENERAL  
.Destroy  
- SETTERS  
.SetOnResizeAction  
.SetOnMinimizeAction  
.SetOnRestoreAction  
.SetDisplay  
.SetMode  
.SetReferenceSize  
.SetScale  
.SetScaleMode  
.SetMinSize  
.SetActive  
.SetTopMost  
.SetResizableEnable  
.SetButtonEnable  
.SetButtonActionEnable  
.SetButtonClear  
- GETTERS  
.GetButtonPressed  

</br>


Rezol_CameraScaler

- GENERAL  
.Destroy  
.Calculate  
- SETTERS  
.SetViewport  
.SetReferenceSize  
.SetSyncConfigsEnable  
.SetScaleMode  
.SetScaleMatchMode  
.SetScaleMatchValue  
.SetCustomAspectRatioEnable  
.SetCustomAspectRatio  
.SetPixelPerfectEnable  


</br>

Rezol_ScreenConfigs

- PRESETS  
.PresetPixelArt  
.PresetHighRes  
- GENERAL  
.SetPixelPerfectEnable  
.SetPixelSmoothMovementEnable  
.SetCustomAspectRatioEnable  
.SetCustomAspectRatio  
- CANVAS  
.SetCanvasScaleMode  
.SetCanvasOffset  
.SetCanvasScale  
- VIEWPORTS  
.SetViewsPreset  
.SetViewsPresetSettings  
.SetViewsMargin  
.SetViewsCustomFunction  
- RENDERING  
.SetRenderResolution  
.SetRenderReferenceSize  
.SetRenderScaleMode  
.SetRenderOptimizeOnMinimize  
.SetRenderAdaptiveResolutionEnable  
.SetRenderAdaptiveResolutionSettings  
.SetFrameSkipEnable  
.SetFrameSkipSettings  
.SetMSAALevel  
.SetVsyncEnable  
- GUI  
.SetGUIResolution  
.SetGUIReferenceSize  
.SetGUIScaleMode  
.SetGUIScaleMatchMode  
.SetGUIScaleMatchValue  
.SetGUIScaleMin  
.SetGUIScalePhysicalUnit  
.SetGUIMaximized  
.SetGUIDPIEnable  
.SetGUIDPIBase  
- DRAWING  
.SetDrawingFilter  







<br><br>


DOCS WORK IN PROGRESS...





</div>








<!--





# Crystal_Renderer()

`Crystal_Renderer()` is essentially responsible for rendering. Here contains the essential stuff to make the lighting & shadows system work (including PBR rendering).  

The renderer is smart and tries to clean up memory when things are deleted, but you should always run `.Destroy()` in the Clean Up event.  

If you're making a split-screen game, you necessarily need two renderers, one for each view port. And when rendering, you will use different cameras to render content. And you will draw the renderer in its appropriate viewport for each player.  
If you are creating shadow casters, you will have to send each thing to different renderers. You will have to send it more than once, for each one, for example. None of this applies if your game is single player.

```gml
manager = new Crystal_Renderer();
```

<br>


## (GENERAL)

## .Destroy()

Destroy the Renderer from memory. Including vertex shadows vertex buffer, collision buffer and pass surfaces.

```gml
.Destroy();
```

<br>


## (SET)

## .SetCullingEnable()

By default, Crystal disables everything outside of the camera. This function allows you to disable this feature.  

This function enables the culling feature, which allows you to **disable Lights, Materials, and Shadow Casters (dynamics and statics) outside of the camera**. Note that "Material Layers", "Renderables" and other things are not touched, just the mentioned.  

Note that **you still have control** over the individual deactivation of materials and shadows (using the `enabled` variable).  

ALL dynamic lights will be disabled outside of the camera view, excluding Direct lights.  

**If the thing is "Dynamic"**: Culling only disables things when the camera is moving or after the defined time, for performance reasons.  

**If the thing is "Static"**: It regenerates at a certain distance (by default, long). Shadows that are out of range are not generated, optimizing GPU usage for lights that cast shadows.  

> NOTE: This implementation is just a stopgap, unfortunately huge (giant) worlds will suffer if you have too many things going at once, since the loop is performed by all items at once. Unless objects are destroyed and materials, shadows, etc are removed. Quadtrees would probably be more efficient, but this will be investigated in the future. For most games this is sufficient, however.

```gml
.SetCullingEnable(enabled);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| enabled | Bool | Defines if culling is enabled. Use -1 to toggle. |  

<br>


## .SetCullingSettings()

Defines the culling settings only.  

```gml
.SetCullingSettings(dynamicsBorderSize, dynamicsMoveDistance, dynamicsAutoUpdateTimer, staticsBorderSize, staticsdynamicsMoveDistance);
```

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| dynamicsBorderSize | Real | Sets the distance from the camera's edge at which dynamic stuff will stop from rendering. Default is 200. Increase this if you notice some things disappearing sooner.
| dynamicsMoveDistance | Real | Distance the camera needs to move to update the culling of dynamic things. Default is 10. Useful to avoid constant updates every frame. If the camera teleports, this should work naturally too.
| dynamicsAutoUpdateTimer | Real | The time (in frames) that the culling state should update if the camera is idle (not moving). Dynamics only.
| staticsBorderSize | Real | Sets the distance from the camera's edge at which static stuff will be regenerated and culled. Default is 2500. Increase this if you notice some things disappearing sooner.
| staticsdynamicsMoveDistance | Real | Distance the camera needs to move to update the culling of static things. Default is 250. Useful to avoid constant updates every frame. If the camera teleports, this should work naturally too.

![HowCullingWorks](./images/HowCullingWorks.png)

<br>
