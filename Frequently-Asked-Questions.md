### What exactly does this mod provide?
This mod provides a co-op multiplayer experience for Cities: Skylines.
You can build a single city together with your friends.

One player opens their game as a server and the other players can join.

### How to download this mod?
You can directly install it from the Steam Workshop: [https://steamcommunity.com/sharedfiles/filedetails/?id=1558438291](https://steamcommunity.com/sharedfiles/filedetails/?id=1558438291).

For other platforms, see the next question:

### How to install without using the Steam Workshop (e.g. Origin or Epic)?
Please follow the instructions on the homepage: [https://citiesskylinesmultiplayer.com](https://citiesskylinesmultiplayer.com/#getting-started)

### How to use this mod?
Install and enable the mod in the Content Manager, then:

#### Server

1. Create a new game or open an existing game (if using an existing game, make a backup!).
2. Open the "Pause Menu" (ESC).
3. Click the `Multiplayer` button at the top of the menu.
4. Update any of the fields to your liking, then click `Create Server`. Tick `List this server publicly` if you want other players to find your game in the public server list.
5. Make sure other players can reach your game (see the "Do I have to forward/open a port?" section below).

#### Client

1. Click `Join Game` on the main menu.
2. Enter the server IP address and your information, or click `Browse Public Servers` to pick a public server.
3. Click `Connect to Server` and wait up to 60 seconds.

When playing on Steam, you can also join a friend's game from your Steam friends list (see "What's the IP address I need to connect to?" below).

### How do I access the chat (type commands or talk to players)?
Press the `T` key on your keyboard and start typing. For a list of commands, type `/help`.

### How to show the chat again after hiding it?
To toggle the chat, press the `T` key on your keyboard or click on the Chirper icon.

### Do I have to forward/open a port?
The mod tries to open the required port automatically through UPnP. You can turn this off by unticking `Enable Port Forwarding (UPnP)` when creating the server.
Additionally, it will use a technique called NAT hole punching to pass through routers and firewalls. This is used by many games and should work fine in most cases.

You can check if your game is accessible from the internet by opening the `Manage Server` panel from the Multiplayer menu.
If it is not reachable, the host will have to manually port-forward the UDP port that was set in the `Host Server` menu (defaults to 4230) on their router and possibly firewall.

An alternative to this is to use a VPN service like Hamachi, ZeroTier or Radmin VPN.
Further troubleshooting guidance can be found on the following wiki page: [Common issues](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Common-issues)

### Do players other than the host also have to forward/open a port?
No, but if you encounter further issues you can try allowing Cities: Skylines through your local firewall.

### What's the IP address I need to connect to?
The host can look up the local (when you're playing over LAN) or external (when playing over the internet) IP address in the `Host Server` menu. The clients need to enter this address to connect.
When playing on Steam, you can also connect through the friends menu by clicking on "Join Game", and the host can invite friends with the `Invite Friends` button in the Multiplayer menu.
Public servers don't need an IP address: click `Browse Public Servers` in the `Join Game` menu and pick one from the list.
If you're playing over a tunneling service like Hamachi, you need to use the IP address that is provided there. The mod also shows the host's Hamachi IP address in the `Host Server` menu.

### How many players are supported?
There's no limit by default, but the host can set one in the `Max Players` field when creating the server. There could be more bugs when more than 2 players play together.

### Which game features are currently synced?

Please click [here](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Supported-Features) to view information on what is currently synced and not synced.

### Are mods supported?
We now have an official modding API. This means that other mods' developers can implement multiplayer support. Currently, there is not much supported here, but assets should work fine. The mod will check that both sides have the same assets installed. A list of known supported (or partially supported) mods can be found [here](https://citiesskylinesmultiplayer.com/supported-mods).

### Are DLCs supported?
Some DLCs are already supported, others are being worked on. You can find the list of supported DLCs [here](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Supported-Features). Just make sure that all players have the same DLCs installed/activated.

### It says "DLCs don't match"
That means that your DLCs don't match ;)<br />
You both need to have the exact same DLCs enabled. Check in Steam to make sure that this is the case (Deluxe Edition also counts as a DLC!)

### Where can I find the game log?
The CSM mod writes its log data to `%localappdata%/Colossal Order/Cities_Skylines/multiplayer-logs/` (on Windows).
See [Folder structure](https://skylines.paradoxwikis.com/Folder_Structure) on where to find the `Cities_Skylines` folder on other platforms.
You can also type `/open-log` into the in-game chat to open the current log file.

### Where can I get more help?
You can join our Discord Server: [https://discord.gg/RjACPhd](https://discord.gg/RjACPhd)

### Is it possible to donate to the project?
Yes, you can donate at: [https://www.patreon.com/CSM_MultiplayerMod](https://www.patreon.com/CSM_MultiplayerMod)

### It doesn't work/Failed to connect
1. Did you enable the mod in the Content Manager?
2. Does the `Manage Server` menu of the host show that the game is reachable from the internet?
3. If not, have you forwarded the port in your router (UDP port 4230) and added an exception in your firewall (or used a VPN like Hamachi)?
4. Do you have the most recent CSM version (check with `/version` in the chat)?
5. Do you both have the same mods/assets/DLCs?
6. Are you using Hamachi or Radmin VPN? If yes, use the IP address from those programs, not the external one shown in the game.
7. Make sure that your firewall and antivirus software allow Cities: Skylines to access the internet.

Further troubleshooting guidance can be found on the [Common issues](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Common-issues) wiki page.

### I can't see X/The games are not synchronized
1. Try disabling all other mods and DLCs.
2. Try restarting the games.
3. If it happens only sometimes, the client can type `/sync` into the chat to resync the game.