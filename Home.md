# Project Tango
## Introduction
Project Tango (name to change later) is an experimental Cities Skylines multiplayer mod based on [Gurkenplayer](https://github.com/Gurkenschreck/Gurkenplayer). The mod will provide an experience where everything is synced between players (using the client-server model). Players will share money, costs, roads, resources etc. In the future it would be nice to add the ability to players to control individual cities, but this is a **HUGE** if.

I'm currently developing this in my free-free time (most of my time being spent studying/working and developing [SoundByte](https://soundbytemedia.com)) so I'd love help! The following information aims to help understand how this mod works and will work in the future, how to set it up, how to use it and how to help develop it.

## Installation
Setting up the mod is very easy. You will need to have Visual Studio 2017 installed (free version works), have not tested on older versions. Simply build the project, this will build the required files, and move these files into your Cities Skylines mod directory. (This is done using Build Events, right click the project -> `Properties`-> `Build Events` -> `Post-build event command line`).

You can manually setup the mod by performing the following
1. Build the project.
2. Create a new folder in your cities skylines mod directory (`%LOCALAPPDATA%\Colossal Order\Cities_Skylines\Addons\Mods`) called `Tango`.
3. Copy the `Tango.dll` file into this folder.
4. Copy `Lidgren.Network.dll` from the `Assemblies` folder into the newly created `Tango` folder.
5. Run cities skylines and enable the mod.

## Usage
1. Create a new game / open an existing game.
2. Click the `Show Multiplayer Menu` button in the top-left of your screen.

## Client-Server Model
This mod uses the client-server model. A user will setup their game as a server and transmit information like currency, roads, needs etc. to all connected clients. Clients will connect to the server and retrieve currency, roads, needs etc. from the server, updating the client UI. 

This is all done by running a UDP server alongside Cities Skylines. This UDP server will interact with the extension methods in the ICities DLL. The following extension methods that I have found useful are below: