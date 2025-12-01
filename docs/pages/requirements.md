
This page contains information on system requirements and compatibility of REZOL.

## Compatibility <!-- {docsify-ignore} -->

REZOL is compatible with all platforms currently supported by GameMaker:

* Desktop (Windows, Mac, Linux);
* Mobile (Android, iOS);
* Browser (HTML5, GX.Games/WASM);
* TVs (Android, tvOS);
* Consoles (Xbox, Playstation, Nintendo Switch 1 & 2, Steam Deck);

It uses only native GML and GLSL ES code, without using any extra dependencies. For extended window functionality (optional), there is a helper extension.


## GameMaker Version <!-- {docsify-ignore} -->

REZOL v1.0+ is compatible with the following versions of GameMaker:
* GameMaker v2024.14.0+ | Runtime v2024.14.0+

> Known issues (from GameMaker):  
v2024.13 and less: disabled `application_surface` causes visual issues. (You will need to enable the application_surface in `REZOL_CFG_ENABLE_APPLICATION_SURFACE`)

GMRT is not yet supported - this may change in the future.


## Runner <!-- {docsify-ignore} -->

REZOL is compatible with both x86, x64 and ARM architectures.
YYC (YoYo Compiler) is also supported.


## Shader Language <!-- {docsify-ignore} -->

REZOL has all shaders written in GLSL ES language (OpenGL for Embedded Systems), which is compatible with all platforms.

<a href="https://en.wikipedia.org/wiki/OpenGL_ES" target="_blank">![GLSL ES](/../images/GLSL_ES.png) </a>


## System Requirements <!-- {docsify-ignore} -->

REZOL works very well on low-end devices.


## Other Assets <!-- {docsify-ignore} -->

REZOL was developed to avoid conflicts with other libraries (such as name clashes), so it should be compatible with all libraries available for GameMaker, including ours.

This also includes Post-Processing FX, Crystal, Scribble, Input, etc.
