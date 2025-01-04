# System Specs
Before downloading the pack please ensure your server meets minimum requirements dont worry if you dont quite get there, We will have a section on our Curse page featuring server running the pack "To be added" that you can join and play on. We may even consider running a official one if people indicated enough intrest and the econmocis worked out.
 
### RAM: 
During testing (0.0.1A) our server with no players idled at 3757MB.
5GB - Minimum
6 - 8GB Recommended

While this isnt a hard and fast rules as a lot goes into calcualting RAM requiremnts we would recommended an additional 2gb for every 10 + Players so for example if you wanted a 100 player server you would need 50gb (players)+ 5GB for server. (of course depending what players do can greatly effect this number)

### CPU: 
Currently more testing is needed on this the test server used during (0.0.1A) was a 12th Gen I5-12600K 3.7ghz this system was also running a client so exact values werent obtainable however even while running both client and server the CPU never reach saturation.

### Storage:
We recommend any modern SSD or M.2 Drive as all are generaly reasonably in peformance avoid HDD due to there slower write/read speeds this will be worse with more players world sizes are generally larger than vanilla due to the higher mountains and mods so ensure plenty of storage for your world one way to mitigate this is using the server.properts max world size setting.

# Download/Installation
1. Download the modpack from CurseForge _**(Link to be added once live)**_ This will download both the client and server files.
## Customising your server.
Feel free to customise your server. We have setup the config for what we think is best, but I'm sure you know better I wouldn't recommend editing mod configs unless explicitly recommended; if you do, we will not provide support.

We strongly recommend you move the server folder out of the main installation file of the client and if self hosting where possible have the server on a seperate computer or harddrive at minimum as between the client and server there are a lot of write to disk operations.

## Server.properties
* `allow-flight=false` During testing, we have not been able to cause a kick unless hacks were used Leave this false, especially if your server is public. If you do get a genuine kick during normal gameplay, please let us know so we can replicate.     
Accepted values:
`true` `false`

* `allow-nether=true` We do not recommend turning this off; doing so will significantly gate lock content for players and make many items impossible to obtain.    
Accepted values:    
`true` `false`

* `broadcast-console-to-ops=true` We recommend leaving this on. All ops on the server to receive a message whenever a command is sent.    
Accepted values:    
`true` `false`

* `broadcast-rcon-to-ops=true` We recommend leaving this on. All ops on the server to receive a message whenever a connection is made will only function for servers using RCON.    
Accepted values:    
`true` `false`

* `difficulty=hard` We do not recommend changing this, but the pack is built around hardcore and hardmode, specifically creating unique challenges for the players.
Accepted values:    
`peaceful (0)`
`easy (1)`
`normal (2)`
`hard (3)`

* `enable-command-block=false` We do not recommend activating command blocks.    
Accepted values:       
`true`
`false`

* `enable-jmx-monitoring=false` Allows remote monitoring for things like Tps spikes or generation errors if you know what your doing go for it otherwise, stay well clear.
Accepted values:       
`true`
`false`

* `enable-query=false` By default set to false but feel free to enable if your using external widgets that need access ensure to setup approariate ports and forwarding if self hosting.    
Accepted values:       
`true`
`false`

* `enable-rcon=false` Disable by default for securtiy but if you wish to remote connect then enable. if your not sure what RCON is then leave this alone.
Accepted values:       
`true`
`false`

* `enable-status=true` This makes the server appear offline in the multiplayer screen if set to false (Stealth mode) players can still connect.    
Accepted values:       
`true`
`false`
* `enforce-secure-profile=false` If this is not enabled, all chat messages will be left unsigned and unable to be reported.Here at Lunar, we belive you, the server host, and the administration team know how best to moderate your server, not a corporate entity. 
Accepted values:       
`true`
`false`
* `enforce-whitelist=true` If your not on the whitelist, the server will kick you we generally recommend for most server to operate a whitelist unless public to help mitigate hosting issues such as greifing.    
Accepted values:       
`true`
`false`
* `entity-broadcast-range-percentage=100` Controls how far away entity data will be sent to the sertver as a percentage we recommend leaving this at 100
Accepted values:       
`10-1000`
* `force-gamemode=true` Forces the server gamemode on join. we recommend leaving this on as if a former operator set themselves to creative before you fired them, they are still in creative. This will ensure that as soon as they rejoin, they will be forced back to survival. Just don't leave your player flying before leaving; bad things will happen.
Accepted values:       
`true`
`false`
* `function-permission-level=4` The default permission level for [functions]. We recommeend leaving this as 4 unless you have a specific reaason not to.    
Level 0 (all) and Level 1 (moderator)    
Level 2 (gamemaster)    
Level 3 (admin)    
Level 4 (owner)    
Accepted values:       
`1`
`2`
`3`
`4`
* `gamemode=survival` Unless you intend to run a creative or custom server, leave this as survival. if playing in hardcore (as intended) dead players will become spectator (ghosts).
Accepted values:       
`survival`
`creative`
`adventure`
`spectator`

* `generate-structures=true` We have done a great amount of mofication to structure spawning, making structures sparse and special; we do not recommend disabling this as it will have uniteted effects and will make progressing to the end near impossible.
Accepted values:       
`true`
`false`

* `generator-settings={}` Allows custom world presets for superflat complicated to cover hear; unless you know what your doing, leave it alone as the world will look stunning.

* `hardcore=true` Before you set this to false, please read the Hardcore section on the wiki. We have made several changes that now make Hardcore fun and less punishing while providing a good reward risk profile, and we really think you and your players will enjoy it the pack is designed around hardcore.    
Accepted values:       
`true`
`false`

* `hide-online-players=false` Whether to disable sending the player list on status requests.    
Accepted values:       
`true`
`false`

* `initial-disabled-packs=` Datapacks to not be auto-enabled on world creation. If you disable any data packs you have invalidated access to support, do not edit this.

* `initial-enabled-packs=vanilla` Do not tweak this datapacks are handled by Paxi. If you add data packs, you have invalidated access to support.

* `level-name=NXGen_Dimensions` The world name and the world directory path. feel free to edit if you wish Please note the wiki will always refer to the folder as such; for simplicity, we recommend leaving this as default.

* `level-seed=` controls the random seed used for generating the world; leave blank unless you know what you want.

* `level-type=largebiomes` The pack was designed with large biomes in mind. Please note that if you wish to use large biomes, please read the additional section on large biomes, as there is a needed workaround to get this working as intended at the moment.    
Accepted values:       
`normal`
`flat`
`Large_biomes`
`amplified`
`single_Biome_surface`

* `max-build-height=256` Currently set to maximum, not sure why you would ever wish to tweak this.

* `max-chained-neighbor-updates=1000000`Restricts updates by default; a million can help against lag machines, etc. We have left this as default; feel free to change if you know what your doing. 

* `max-players=20` left at default feel free to customise ensure your hardware and connection can support the player quanity please keep in mind modded server cannot support as many players as vanilla due to the higher demands placed by mods.

* `max-tick-time=60000` The maximum time a tick can take in milliseconds if the server eceeds the value then it wqill forcefully shut the server down -1 will disable this protection we have left this as default if you know what your doing feel free to customise otherwise leave it alone.

* `max-world-size=22570789` The vanilla max value is 29,999,984 which is larger than earth. So we asked chat GPT it showed us some complex formuilas and we proceed to verify none of what it said as it sounded good to us and we went with a more modest 22,570,789. feel free to customise this though you cannot exceed 29999984.

* `motd=&b&l&nNXGen&r&f&n &f&nServer&r &6&k- &4Configure me&r &k:)` The message that displays on the multiplayer menu you really should change this so you dont look like a complete ameture. https://mctools.org/motd-creator

* `network-compression-threshold=512` I recommend you leave this default, especially if you have no idea what this is. Values lower than 64 are pointless and do not exceed 1500.    
Accepted values:       
`64 - 1500`

* `online-mode=true` Whether to only allow players verified with the Minecraft account database to join.
Set this to false only if the player's server is not connected to the Internet. Hackers with fake accounts can connect if this is set to false! If minecraft.net is down or inaccessible, no players can connect if this is set to true. Setting this variable to off purposely is called "cracking" a server, and servers that are present with online mode off are called "cracked" servers, allowing players with unlicensed copies of Minecraft to join.
* `op-permission-level=4` If your server is intended to go public, we recommend you get proper permission and leave this alone; you should only OP the owner as general good practice. 
Level 0 (all) and Level 1 (moderator)    
Level 2 (gamemaster)    
Level 3 (admin)    
Level 4 (owner)    
Accepted values:       
`1`
`2`
`3`
`4`
* `player-idle-timeout=0` Kicks players for AFK by default this is disabled as there is lots of reasons ingame a player may opt to wait idle if this server is for more than friends we recommend enabling this value is in minutes.

* `prevent-proxy-connections=false`Whether to kick players if the ISP/AS sent from the server is different from the one from Mojang Studios' authentication server. I wouldnt recommend changing this as modern day banning blocks UUID rather than IP.    
Accepted values:       
`true`
`false`

* `pvp=true` Completly upto you and what you want your server to be PVP or PVE.    
Accepted values:       
`true`
`false`

* `query.port=25565` Change to a valid port, if your using a provider please check the correct port to use

* `rate-limit=0` The maximum amount of packets a player can send before getting kicked. Unless you know what your doing leave this at 0 (Dsiabled)
* `rcon.password=` If using RCON enter the password you wish to use. if you leave this blank RCON will remain disabled.
* `rcon.port=25575`Port used for RCON, if using a a host provider please check the valid port to use.
* `require-resource-pack=false` The vast majority of clients will be running the offical rescource pack if you want to force this you can as can stop rescource packs that enable cheating. 
Accepted values:       
`true`
`false`
* `resource-pack=`must be a valid url for the rescource pack.   

* `resource-pack-prompt=` Adds a custom message if rescource pack is required if empty will be default

* `resource-pack-sha1=` An optional SHA-1 digest of the resource pack, in lowercase hexadecimal. It is recommended to specify this, because it is used to verify the integrity of the resource pack.

* `server-ip=` What IP address the server listens. Never fill this out it will only cause you issues

* `server-port=25565` Main port for the server if your using a server host ensure this is set to the correct port.

* `simulation-distance=5` Max distance from players entity data will start being sent.     
Accepted values:     
`3-32`

* `snooper-enabled=false` Mojang spy agent all jokes aside its to send data to mojang creates extra load on server. Strongly recommended to leave disabled.    
Accepted values:       
`true`
`false`

* `spawn-animals=true` Easy to guess what this is strongly recommended you leave this enabled severe gameplay impact having no animals.    
Accepted values:       
`true`
`false`
* `spawn-monsters=true` Easy to guess what this is strongly recommended you leave this enabled severe gameplay impact having no monsters.    
Accepted values:       
`true`
`false`
* `spawn-npcs=false` Disables spawn eggs, if for any reason you want spawn eggs working just enable this.
Accepted values:       
`true`
`false`
* `spawn-protection=0` We have disabled spawn protection if your planning on hosting a public server find a better soloution the vannilla implmentation is flawed.  There are several indirect ways to bypass spawn protection, namely activating pistons, dispensers, explosives and using mob griefing.    
Accepted values:       
`0-16`
* `sync-chunk-writes=false` set to false we dont recommend changing this it allows the server to save chunks off the main thread, lessening the load on the main tick loop.    
Accepted values:       
`true`
`false`

* `text-filtering-config=` Suppose to be a word ban feature seems like its meant for realms not sure really, as text chat is range based in the modpack and VOIP is encouraged more so pointless.

* `use-native-transport=true` Only benefits you if your running the server on Linux. if your running the server of a windows PC this setting will do nothing just leave it be.    
Accepted values:       
`true`
`false`
* `view-distance=8` I dont recommend upping this as this is by far in combination with simulation the biggest peformance hit. All clients are running Distant horizons so over time and exploration this will be less noticable with time.    
Accepted values:     
`3-32`

* `white-list=true` Enables the whitelist we generally recommend for most server to operate a whitelist unless public to help mitigate hosting issues such as greifing.     
Accepted values:       
`true`
`false`

# Large Biomes - Workaround
### Warning: 
There is currently a bug when using large biomes If you wish to use large biomes on your server please follow the instructions.

1. Create the world in single player with large biomes enabled.
2. Locate the save folder \NXGen 1.20.1\instance\saves (Your exact directory may differ depending on your launcher; please consult your launchers help guide)
3. Move the entire world folder to the serverfolder (NXGen 1.20.1\Server - MOVE\servers\NXGen  - DefaultServer)
4. Rename the folder of the world to "NXGen_Dimensions" (if you have edited the config, then use the name of the edited config file; if your not sure, then dont edit config files; restore the default config file to the server)

## Port Forwarding
Words go here

## Connecting to your new server 
Congratulations the server has started sucsfully! if this isnt the case go back a few steps try and work it out where it all went wrong if you still cant get it working feel free to ask for support we will do our best to help.

Now your server is running im sure your eager to take a walk in your new online paradise first you will need to add yourself to the whitelist go to the console tab on your running server. type `whitelist add Jakaya` if your not using the packaged MC Server Soft `/whitelist add Jakaya` just dont forget to change the name if you have just added me to your whitelist thankyou please feel free to pop me the IP id love to come see all the amazing things you and your players have built.

Now your connected we need to fix the clouds you may not see it yet but mountain + bad weather = visual glitches at least until simple clouds resolve internal cloud rendering do not go lower than `/simpleclouds clouds height set 300` as mentioned you can go higher than this if you like I personally use `/simpleclouds clouds height set 550` as this is just less than double build height meaning the clouds always feel close but not to far either.

So hopefully after going through all the settings doing all the port forwarding and all the normal setup bits you now have a server running the provided MC server soft comes with built in backup features and schedulers if your not using the software then you may need to add some mods to support this.

# Tips:
* Pre Gen your world we are currently considering adding chunky the modpack but testing is required.
* Start with a few players to see how your hardware peforms as values will likely differ to the wiki due to specific hardware.
* Seriously consider the benefits the hardcore gamemode provides and encourage your player base to consider the benefit of proper risk and rewards while I understand its not for everyone we have made a real effort to make it a more engaging mode of play.
* Encourage your users to utilise the VOIP its really immersive. 
* Avoid Oping yourself from personal experince having access to commands encourages me to use them enjoy playing as a player.
* Have fun. We made the pack to reignite our love of the game we hope it provides you the same.
* Ask for help. While im sure a lot of my british sarcasm has inevitably made it through the many iterations of this document we genuinally want you to enjoy and your community to have fun we can promise to have the answers but we will do our best to support you through it even if its just a offer to share a virtual cup of tea.

