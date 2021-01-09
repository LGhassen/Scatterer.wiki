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

The planets list file serves as a "master list" and holds the general settings for planets and sunflares. Simply list the name of the CelestialBody to add a sunflare to here, and a corresponding sunflare will be loaded from the matching sunflare config file.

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

#### Syntax version 2

#### Syntax version 1

### Config examples