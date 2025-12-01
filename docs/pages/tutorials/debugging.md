
## Debugging Rezol <!-- {docsify-ignore} -->

You can display a full Debug UI to test Rezol in real-time. This includes testing settings while the game is running, in a non-destructive way.  

![Console](/./images/DebugUI.png)

To display the UI, all you need to do is call the following function:

```gml
// show debug UI and inspect the configs struct
rezol_debug_show(true, id);
```

This will cause the UI to be created and search for Rezol classes to inspect in the current instance (id).

| Name | Type | Description |  
|-----------|:-----------:|-----------:|  
| show | Bool | If true, the UI will be created. If false, the existing UI will be destroyed. |  
| originInstance | Id.Instance | The origin instance to find Rezol constructors to inspect. Example: `id`, to find from self instance. |  
| classInstance | Struct | The struct returned from a constructor/class. Let it blank/undefined if you want the Debug UI to search it for you, in the current object/context. | 
| isOpened | Struct | If true, the UI starts opened. |  
| startMaximized | Struct | Windows will appear maximized. |  

There are several options in the UI that you can experiment with to learn how to use Rezol.

Usage example:

```gml
configs = new Rezol_ScreenConfigs(); // already exist

// show debug UI and inspect the configs struct
rezol_debug_show(true, id, configs);
```
