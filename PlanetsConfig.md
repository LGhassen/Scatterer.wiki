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

#### Config points

### Generating precomputed atmospheric scattering tables

## Ocean configuration