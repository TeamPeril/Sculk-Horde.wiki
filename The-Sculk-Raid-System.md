# Introduction

**WARNING: THIS FEATURE IS ONLY AVAILABLE IN `1.20.1-0.7.0-BETA11` AND ABOVE**

The Sculk Raid system is a means to enable the horde to spread it's infestation across the land. If a Sculk Enderman investigates a point of interest and finds anything of value to the Horde, a Sculk Raid will commence and attempt to destroy all relevant targets.

# How do Sculk Raids Start?
Currently, this is a in-development feature. If you wish to enable it, enable experimental features in the Sculk Horde config file. [The Gravemind](https://github.com/TeamPeril/Sculk-Horde/wiki/The-Gravemind-System) must also be in stage Immature or later. Sculk Raids start through two different means. When a Sculk Mob dies, it's position of death will be saved. The Gravemind will then investigate this location to see if there are any Priority Raid Target Blocks (I.E. Beds, Doors, Crafting Tables, etc) in the immediate vicinity. If it finds at least one, the raid cooldown has ended, and this particular area has not been raided for a long time, a Raid will commence.

Additionally, if you get the Sculk Lure effect from a Sculk Spore Spewer, your location will be tracked and all positions you visited will be investigated to scout out for Priority Raid Targets.

# Scouting
A Sculk Enderman will be sent to investigate the location. If it is not killed within 8 Minutes, the next stage of the Raid will start. If you do manage to kill the Sculk Enderman, you will have successfully prevented the raid!

# Finding a Spawn Location
The Gravemind will attempt to find a suitable spawn location for units to spawn. The units will spawn further away from the raid location. Generally speaking, it will attempt to locate a flat-ish area to spawn these mobs in with a suitable path to the raid location. If the location meets all the correct criteria for a suitable raid, Wave 1 will begin. If no suitable spawn location is found, the raid will fail and not be commenced.

# Waves
There are currently 10 waves. Each wave last a maximum of 15 minutes. A wave will end once it reaches the alloted time or if you kill all wave participants. Wave participants will have the glowing effect. Each wave you will meet an army of Sculk foes escorting Sculk Creepers. These creepers will attempt to destroy Priority Raid Targets(I.E. Beds, Doors, Crafting Tables, etc). It is your job to stop them from destroying these objectives. The escorts of these creepers will attempt to stop you from killing these creepers.

# The Final Wave
Once you reach the final wave, the Sculk Enderman Boss will appear. He is really strong and will use all his special abilities against you. Your in the fight for your life.

# The End of the Raid.
Once the raid succeeds or fails, the Sculk Horde will consider your area to be a no raid zone. No raids within 1000 blocks of this location will commence for 5 real life hours. if the raid was successful, a Sculk Spore Spewer will be summoned on location to infest the area and consume all life.
