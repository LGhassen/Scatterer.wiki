This section describes the basic mod settings, it's aimed at end-users

***

### Accessing the settings:

Settings can be accessed from the KSC menu by clicking on the scatterer button

![](https://i.imgur.com/zJgtKks.png)

Or by editing directly the config file scatterer/config/config.cfg

### Settings description:

#### useEclipses

Set to True or False, when enabled will show eclipse effects on the atmosphere and clouds (sky and scaledSpace only, doesn't affect local haze effect for now).

#### terrainShadows

Set to True or False, when enabled will enable the game's terrain to cast shadows (the game's terrain doesn't cast shadows by default), and increase the distance shadows are visible from.

#### shadowNormalBias and shadowBias

Settings to fine-tune the shadows and fix artifacts. These are unity settings which are explained and detailed [here](https://docs.unity3d.com/Manual/ShadowOverview.html)
Only applied if terrainShadows are activated.

#### shadowsDistance

Distance in meters at which shadows will be visible. Note: Increasing the distance makes shadows less precise, read more about shadow-mapping if you are interested to know why.

#### useRingShadows

Set to True or False, when enabled Kopernicus Rings will cast shadows on the atmosphere. Said to be bugged in current version, haven't looked into it again.

#### useOceanShaders

Set to True or False, when enabled will replace the game's ocean with a custom ocean system. One of the most performance taxing features in Scatterer. If you set this to False in the game menu, you have to restart the game for the stock ocean to re-appear.

#### shadowsOnOcean

Set to True or False, when enabled shadows appear on the custom ocean's surface.

#### oceanSkyReflections

Set to True or False, when enabled the custom ocean surface will reflect the sky, giving it a much more realistic look.

TODO: pictures of before/after

#### oceanPixelLights

Set to True or False, when enabled, secondary lights (ie ship, kerbal lights) will illuminate the ocean surface.

#### underwaterLightDimming

Set to True or False, Sunlight gets darker the deeper you go underwater, until disappearing.

#### m_fourierGridSize

Set to power of two, max is 256. Size of the fourier grid used for the ocean surface. Basically 64 is faster but the ocean surface may look to be repeating, 128 is the sweet spot between quality performance, 256 is the highest quality.

#### fullLensFlareReplacement

Set to True or False, replaces the stock sunflare shader with a custom shader (that can occlude objects).

TODO: pictures of before/after

#### sunlightExtinction

Set to True or False

#### autosavePlanetSettingsOnSceneChange = False
#### disableAmbientLight = True
#### integrateWithEVEClouds = True

#### showMenuOnStart = True


#### overrideNearClipPlane = False
#### nearClipPlane = 0.209999993