This section describes how to configure sunflares, it is aimed at modders and advanced users.

- [Overview](#overview)
- [Configuration](#configuration)
  * [Planets list](#planets-list)
  * [Sunflare configuration](#sunflare-configuration)
    + [Flares and Ghosts](#flares-and-ghosts)
    + [Config format](#config-format)
      - [Syntax version 2](#syntax-version-2)
      - [Syntax version 1](#syntax-version-1)
    + [Config Examples](#config-examples)

# Overview

Sunflares in Scatterer require an entry in the global planets list file, and a per-sunflare config file with the detailed configuration. Sunflare configs have two different syntaxes, the old one is kept for compatibility with older configurations.

Sunflares can be configured from the in-game UI starting from scatterer version 0.0760.

# Configuration
## Planets list

For versions 0.0723 and prior, the planets list file serves as a "master list" and holds the general settings for planets and sunflares. Simply list the name of the CelestialBody to add a sunflare to here, and a corresponding sunflare will be loaded from the matching sunflare config file. This is no longer needed from version 0.0765 onwards (currently unreleased), only the sunflare config.

Structure of the planetsList file:

	Scatterer_planetsList
	{
		scattererCelestialBodies
		{
        		...
        	}
        	sunflares
        	{
        		Item = name
        	}
   	 }

## Sunflare configuration

### Flares and Ghosts

A scatterer sunflare is composed of flares and ghosts. The distinction is very simple, flares are centered on the sun, while ghosts can move around on an invisible line in the direction going from the center of the sun to the center of the screen (and beyond). Flares can vary in brightness and scale, while ghosts have a fixed scale and vary only in brightness.

Example:
Flares only:

![](https://thumbs.gfycat.com/WiltedUnfinishedJoey-size_restricted.gif)

Flares+ghosts:

![](https://thumbs.gfycat.com/EnormousPopularCougar-size_restricted.gif)

### Config format

A sunflare config file has the following structure

	Scatterer_sunflare
	{
		name
		{
			syntaxVersion = value
			key = value
			...
		}
	}

Where the name is the celestial body's name, and has to match the name entered in the planets list file.

SyntaxVersion determines the version of the syntax used. SyntaxVersion 1 refers to the original syntax format that was added since sunflares were created. If no syntax version is entered in the config file, it will default to 1 to keep compatibility with older configs that existed before version 2 was added.

If you are creating a new sunflare, just use syntax version 2.

Both syntax versions take:
* 2 flare textures: each can have 1 instance, configurable separately for intensity, aspect ratio and scale.

* 3 ghost textures: each can have 8 instances, configurable separately for intensity, aspect ratio, scale and position.

#### Syntax version 2

#### Syntax version 1

This is the old version of the syntax and has a few limitations on how much control it offers and some hardcoded texture names.

The flare texture names are hardcoded to "sunFlare.png" and "sunSpikes.png". Despite the difference in name they both function the same way. Both textures need to be included even if not in use.

The ghost texture names are hardcoded to "Ghost1.png", "Ghost2.png" and "Ghost3.png". All 3 textures need to be included even if not in use.

| Variable      | Description | Example |
| ------------- |-------------  |-------|
| assetPath      | path to sunflare textures, relative to GameData     | "assetPath = scatterer/config/Sunflares/Sun"
| flareColor     | color of the sunflare      | "flareColor = 1.0,1.0,1.0" for white
| flareSettings  | settings for the first flare ("sunFlare.png"), the values are intensity, aspect ratio, and the inverse of scale (1/scale). The intensity is the brightness of the flare. Aspect ratio refers to the aspect ratio you want the flare to be displayed in, regardless of the aspect ratio of your texture, 1 will always display a square texture. The aspect ratio is expressed as height/width, meaning 0.5 will produce a wide texture. Inverse scale means a smaller value will produce a bigger flare, scales are passed to the shader as inverses and this was left this way as an oversight.    | "flareSettings = 1.0,1.0,1.0" for a bright square flare. "flareSettings = 1.0,0.5,0.7" for a bigger and wider flare
| spikesSettings | same as above but for for the second flare ("sunSpikes.png")     | "spikesSettings = 0.6,1,1"

### Config examples

#### V2 syntax for the stock sun:

	Scatterer_sunflare
	{
	    Sun
	    {
	        syntaxVersion = 2
	        flareColor = 1.0,1.0,1.0
	        flares
	        {
	            Item
	            {
	                texture = scatterer/config/Sunflares/Sun/sunFlare.png
	                displayAspectRatio = 1
	                scaleCurve
	                {
	                    key = 1 5 0 -0.200
	                    key = 55 1.05 -0.007 -0.0012
	                    key = 2500 0.2 0 0
	                }
	                intensityCurve
	                {
	                    key = 2 0.0 0 0
	                    key = 11 0.6 0 0
	                }
	            }
	            Item
	            {
	                texture = scatterer/config/Sunflares/Sun/sunSpikes.png
	                displayAspectRatio = 1
	                scaleCurve
	                {
	                    key = 1 5 0 -0.200
	                    key = 55 1.05 -0.007 -0.0012
	                    key = 2500 0.0 0 0
	                }
	                intensityCurve
	                {
	                    key = 2 0.0 0 0
	                    key = 11 0.6 0 0
	                }
	            }
	        }
	        ghosts
	        {
	            Item
	            {
	                texture = scatterer/config/Sunflares/Sun/Ghost1.png
	                intensityCurve
	                {
	                    key = 2 0.0 0 0
	                    key = 11 1 0 0
	                    key = 500 1 0 0
	                    key = 2500 0 0 0
	                }
	                instances
	                {
	                    Item
	                    {
	                        intensityMultiplier = 0.54
	                        displayAspectRatio = 0.65
	                        scale = 0.434
	                        sunToScreenCenterPosition = 0.5
	                    }
	                    Item
	                    {
	                        intensityMultiplier = 0.54
	                        displayAspectRatio = 1
	                        scale = 0.166
	                        sunToScreenCenterPosition = 0.7
	                    }
	                }
	            }
	            Item
	            {
	                texture = scatterer/config/Sunflares/Sun/Ghost2.png
	                intensityCurve
	                {
	                    key = 2 0 0 0
	                    key = 11 1 0 0
	                    key = 500 1 0 0
	                    key = 2500 0 0 0
	                }
	                instances
	                {
	                    Item
	                    {
	                        intensityMultiplier = 0.135
	                        displayAspectRatio = 1
	                        scale = 0.333
	                        sunToScreenCenterPosition = 0.9
	                    }
	                    Item
	                    {
	                        intensityMultiplier = 0.054
	                        displayAspectRatio = 1
	                        scale = 0.125
	                        sunToScreenCenterPosition = 1.1
	                    }
	                    Item
	                    {
	                        intensityMultiplier = 0.054
	                        displayAspectRatio = 1
	                        scale = 0.25
	                        sunToScreenCenterPosition = 1.3
	                    }
	                    Item
	                    {
	                        intensityMultiplier = 0.054
	                        displayAspectRatio = 1
	                        scale = 0.2
	                        sunToScreenCenterPosition = 1.5
	                    }
	                }
	            }
	        }
	    }
	}

#### V1 syntax for the stock sun

	Scatterer_sunflare
	{
		
		Sun
	
		{
			assetPath = scatterer/config/Sunflares/Sun
	
			flareColor = 1.0,1.0,1.0
	
			//sunFlare.png
			flareSettings = 0.45,1,0.85
			
			//sunSpikes.png
			spikesSettings = 0.6,1,1
			
			sunGlareFadeDistance = 250000
	
			ghostFadeDistance = 13500000
			
			//Ghost1.png
			ghost1SettingsList1  //2 used slots, 2 unused
			{
				Item = 0.54,0.65,2.3,0.5
				Item = 0.54,1,6,0.7
			}
			
			//4 more unused slots for ghost 1
			ghost1SettingsList2
			{
			
			}
			
			//Ghost2.png
			ghost2SettingsList1
			{
				Item = 0.135,1,3,0.9
				Item = 0.054,1,8,1.1
				Item = 0.054,1,4,1.3
				Item = 0.054,1,5,1.5
			}
			
			//4 more unused slots for ghost 2
			ghost2SettingsList2
			{
			
			}
			
			//8 unused slots for ghost 3
			ghost3SettingsList1
			{
			
			}
			
			ghost3SettingsList2
			{
			
			}
		}
	}