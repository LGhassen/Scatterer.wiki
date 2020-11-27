This section describes how to configure planets, it is aimed at modders and advanced users.

- [Overview](#overview)
- [Configuration](#configuration)
  * [Planets list](#planets-list)
  * [Atmosphere configuration](#atmosphere-configuration)
    + [Config format](#config-format)
    + [Generating precomputed atmospheric scattering tables](#generating-precomputed-atmospheric-scattering-tables)
  * [Ocean configuration](#ocean-configuration)

# Overview

Planets in Scatterer require a global planets list file, which configures the general settings for planets, per-planet config files for the atmosphere and ocean, and precomputed atmospheric scattering tables for each atmosphere. We will go over each of these, however note that to generate the precomputed atmospheric scattering tables, a machine with DirectX 11 support is needed.


# Configuration
## Planets list

The planets list file serves as a "master list" and holds the general settings for each planet. If your planet is not on this list it will not have scatterer effects on it.

The game’s configNode system is used, a planetsList file is included with the stock config for stock planets, but it can be overridden and modified with ModuleManager patches.

The planets list file has the following structure

	Scatterer_planetsList
	{
		scattererCelestialBodies
		{
			Item
			{
				key = value
			}
        	}
   	 }

Key values to use in the planetsList file:

| Variable | Description| Example|
| ----------| ---------- | ----- |
| celestialBodyName | Name of the celestial body to apply the effect to | "celestialBodyName = Kerbin" |
| transformName | The transform name of the body, typically this should be the same as the celestialBodyName, but this is not the case for some modded planets (to recheck if this is still useful) | "transformName = Kerbin" |
| loadDistance | Distance from the camera at which the effects should be loaded for this body, in meters. | "loadDistance = 100000000" |
| unloadDistance | Distance from the camera at which the effects should be unloaded for this body, in meters. | "unloadDistance = 200000000" |
| hasOcean | If the planet has an ocean. When this is enabled and the ocean shaders are enabled, an ocean config will be loaded for the planet. | "hasOcean = True" |
| flatScaledSpaceModel | If the scaled space planet (the planet as seen from high orbit or map view) should have flat, uniform atmospheric scattering, or the scattering should respect the planet's features (mountains etc), see comparison: ![](https://i.imgur.com/qHxcgPZ.jpg) Also, in some cases where the planet's model does not have enough detail, surface polygons can be shaded as features, which makes the polygonal nature result in very apparent artifacts: ![](https://i.imgur.com/bNTTCe2.jpg) in this case enable flat shading to avoid them. | "flatScaledSpaceModel = True" |
| usesCloudIntegration | If the planet should show scattering and extinction effects on it's EVE clouds (if they are available) | "usesCloudIntegration = True" |
| mainSunCelestialBody | The name of the celestial body of the sun lighting this planet. | "mainSunCelestialBody = Sun" |
| sunColor | Color of sunlight, can be modified for colored suns, will affect the scattering look. | "sunColor = 1.0,1.0,1.0" for standard white sunlight |
| eclipseCasters | A list of bodies that can cast eclipses on this planet, Items should be separated by a line break. | eclipseCasters { Item = Mun } |

## Atmosphere configuration

The game’s configNode system is used, you can add a .cfg file, or use ModuleManager patches.

All of these settings can be changed in-game from the scatterer UI (alt+f10/f11) apart from the settings related to the precomputed atmospherc scattering tables. Changes will be lost on scene changes unless you manually press the save button or enable the option "autosavePlanetSettingsOnSceneChange" from the general scatterer config, see: https://github.com/LGhassen/Scatterer/wiki/GeneralConfig#autosaveplanetsettingsonscenechange

Note that you can't save changes to settings applied via ModuleManager patches from the UI.

### Config format

An atmosphere config file has the following structure

	Scatterer_atmosphere
	{
		Atmo
		{
			key = value
			...
		
			configPoints
			{
				Item
				{
					key = value
					...
				}
			}
		}
	}

It has some global settings and a list of "configPoints" which will be explained below.

#### Global settings

The embedded images can be enlarged with right click -> view image

| Variable      | Description | Example |
| ------------- |-------------  |-------|
| name      | Name of the celestial body, has to match the name entered in the planetsList file     | "name = Kerbin"
| assetPath | The path under GameData where the precomputed inscattering tables are located, nothing will work without this     | "assetPath = scatterer/config/Planets/Kerbin/Atmo"
| atmosphereGlobalScale          | Scales the atmosphere "whole cloth", including the radius where atmosphere starts. As if the atmosphere was applied to a bigger or smaller planet. Not recommended not modify. In previous versions of KSP this was useful where a planet's model was slightly smaller than the radius but this doesn't seem to be the case anymore. Comparison: Values of 1 and 1.02 ![](https://i.imgur.com/IuMdAY7.jpg)  | "atmosphereGlobalScale = 1"
| experimentalAtmoScale          | Scales the atmosphere height without scaling the planet radius. Scaling atmospheres via the config tool can be finnicky and require regenerating the atmosphere every time, this setting can be used to scale the atmosphere without regenerating and allow previewing directly in-game. Essentially this rescales Rt (see below) such that Rt = Rt + (Rt-Rg) * experimentalAtmoScale. Comparison: Values of 2 and 10 ![](https://i.imgur.com/QmZLWwr.jpeg)          | "experimentalAtmoScale = 1"
| flattenScaledSpaceMesh          | The scaled space planet is what you see from high orbit or map view, it is rendered "behind" the actual terrain. The problem is the terrain and the scaled space planet don't always match, causing the scaled planet to be visible behind terrain edges, which can result in this kind of artifact (enlarge image): ![](https://i.imgur.com/YzxZYt1.jpg) or this kind of artifact: ![](https://i.imgur.com/xlS70ol.jpg) Use this setting to flatten the scaled planet so it's hidden, 0 means no change, 1 makes the scaled planet a flat sphere | "flattenScaledSpaceMesh = 0.6" for the stock Kerbin
| cloudColorMultiplier          || 
| cloudScatteringMultiplier          || 
| cloudSkyIrradianceMultiplier          || 
| EVEIntegration_preserveCloudColors          || 
| volumetricsColorMultiplier          || 
| godrayStrength          || 
| godrayCloudAlphaThreshold|| 
| specR       | |
| specG       ||
| specB       ||
| shininess       ||
| rimBlend          ||
| rimpower          ||
| Rg      | Radius of the planet used to generate the precomputed inscattering tables (refer to the section "Generating precomputed atmospheric scattering tables"). The value here isn't important, but ratio of Rt/Rg is. Upon atmosphere load the Rt and Rg will be scaled to the new planet. This way you can use for example the same atmosphere used for Kerbin on Earth without any adjustments | "Rg = 600000"
| Rt      | Radius of the atmosphere (Rg + atmosphere height), the ratio of Rt/Rg should match what was used in the config tool (refer to the section "Generating precomputed atmospheric scattering tables")      | "Rt = 608490.375"
| RL      | RL = Rt + epsilon, only used in the config tool, not in-game. May be saved here for reference in case you need to regenerate an atmosphere| "RL = 609000"
| BETA_MSca      | Scatter coefficient for mie (has to match what is used in the config tool)   | "BETA_MSca = 0.004,0.004,0.004"
| m_betaR       | Scatter coefficient for rayleigh  (has to match what is used in the config tool)     |  "m_betaR = 0.0058,0.0135,0.0331"
| m_mieG       | Asymmetry factor for the mie phase function (can be adjusted in-game)     |  "m_mieG = 0.78"
| HR       | Half height for the atmosphere air density (has to match what is used in the config tool)     | "HR = 10"
| HM       | Half height for the particle density (has to match what is used in the config tool)     |  "HM = 1.20000005"

#### Config points

### Generating precomputed atmospheric scattering tables

## Ocean configuration