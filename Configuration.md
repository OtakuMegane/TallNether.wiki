NOTE: This is for configuration on Minecraft 1.15.2 and earlier. For 1.16 and up see here: [[1.16 Configuration|1.16--Configuration]]

TallNether will by default ignore any world not specified in the config file. 'enabled' is the only setting required; all other settings have built-in defaults that will be used if you do not put them in the config. Setting max-height or attempt values to 0 will disable generation of that item.

If you need an extra copy of the base config file you can get it here: [config.yml](https://raw.githubusercontent.com/OtakuMegane/TallNether/master/TallNether/src/main/resources/config.yml)

Please note that many aspects of Minecraft's world generation are complex, not to mention the obfuscated code. I've spent considerable time experimenting and working out what all these settings really do but sometimes it's not 100% clear how something works or certain settings may cause odd behaviors. If possible it is recommended to experiment with the plugin on a test server or map first to be sure you like the result.

Increasing the values for things like fire and glowstone significantly will affect the generation load. So don't go too crazy unless you don't mind lag when generating new chunks.

When setting custom coordinates for where the Far Lands begin, the exact beginning may be off by several blocks in either direction; this is due to the noise generator working with 4-block intervals.

| Setting | TallNether Default | Minecraft Default | Effect |
|---|---|---|---|
| enabled | false | N/A | Whether or not TallNether is enabled for the world. **This setting is required.**|
| farlands | false | false | This will enable the classic Far Lands to generate should you go out that far in the nether. |
| special-travel-agent | true | N/A | Allows TallNether to scan for portals up to 256 when traveling to the Nether (vanilla Minecraft only checks up to 128). Does not affect returning from the nether to the Overworld.|
| lowX | -12550824 | -12550824 | The lowest coordinate along the x-axis before the Far Lands begin. |
| lowZ | -12550824 | -12550824 | The lowest coordinate along the z-axis before the Far Lands begin. |
| highX | 12550824 | 12550824 | The highest coordinate along the x-axis before the Far Lands begin. |
| highZ | 12550824 | 12550824 | The highest coordinate along the z-axis before the Far Lands begin. |
| lava-sea-level | 48 | 32 | Sets what layer of the world the lava seas will be at. |
| | | | | 
| generate-gravel | true | true | Whether to generate gravel. Does not work after MC 1.12|
| generate-soulsand | true | true | Whether to generate soulsand. Soulsand and nether wart inside fortresses will still generate even when this is set to false. Does not work after MC 1.12|
| gravel-soulsand-limit | 128 | 64 | This is the maximum height that soul sand and gravel will generate at. Does not work after MC 1.12|
| | | | | 
| flat-bedrock-ceiling | false | false | Changes the bedrock ceiling to a flat layer. **PaperSpigot:** If not specified in config.yml, this will default to Paper's world-specific setting. |
| flat-bedrock-floor | false | false | Changes the bedrock floor to a flat layer. **PaperSpigot:** If not specified in config.yml, this will default to Paper's world-specific setting. |
| | | | | 
| generate-fortress | true | true | Whether to generate nether fortresses or not. **PaperSpigot:** If not specified in config.yml, this will default to Paper's world-specific setting. |
| fortress-min | 64 | 48 | Minimum height for nether fortresses |
| fortress-max | 90 | 70 | Maximum height for nether fortresses |
| | | | | 
| lavafall-attempts | 16 | 8 | How many times to attempt creating a lavafall. |
| lavafall-min-height | 4 | 4 | Minimum height for lavafall generation |
| lavafall-max-height | 248 | 120 | Maximum height for lavafall generation |
| | | | | 
| fire-attempts | 20 | 10 | How many times to attempt generating fire. Chooses a random number of actual attempts, up to this setting. |
| fire-min-height | 4 | 4 | Minimum height for fire |
| fire-max-height | 248 | 120 | Maximum height for fire |
| | | | | 
| glowstone1-attempts | 20 | 10 | First round of glowstone generation. Chooses a random number of actual attempts, up to this setting. |
| glowstone1-min-height | 4 | 4 | Minimum height for the first round of glowstone. |
| glowstone1-max-height | 248 | 120 | Maximum height for the first round of glowstone. |
| | | | | 
| glowstone2-attempts | 20 | 10 | How many attempts to generate glowstone on the second round. The second round is done in a normal loop. |
| glowstone2-min-height | 0 | 0 | Minimum height for the second round of glowstone. |
| glowstone2-max-height | 256 | 128 | Maximum height for the second round of glowstone. |
| | | | | 
| brown-shroom-attempts | 2 | 1 | How many attempts to generate brown mushroom patches. |
| brown-shroom-min-height | 0 | 0 | Minimum height for brown mushrooms. |
| brown-shroom-max-height | 256 | 128 | Maximum height for brown mushrooms. |
| | | | | 
| red-shroom-attempts | 2 | 1 | How many attempts to generate red mushroom patches. |
| red-shroom-min-height | 0 | 0 | Minimum height for red mushrooms. |
| red-shroom-max-height | 256 | 128 | Maximum height for red mushrooms. |
| | | | | 
| quartz-attempts | 32 | 16 | How many attempts to generate nether quartz |
| quartz-min-height | 10 | 10 | Minimum height for nether quartz |
| quartz-max-height | 246 | 108 | Maximum height for nether quartz |
| | | | | 
| hidden-lava-attempts | 32 | 16 | How many attempts to generate hidden lava inside netherrack |
| hidden-lava-min-height | 10 | 10 | Minimum height for hidden lava |
| hidden-lava-max-height | 246 | 118 | Maximum height for hidden lava |
| | | | |
| magma-block-attempts | 4 | 4 | How many attempts to generate veins of magma block |
| magma-block-min-height | 43 | 27 | Minimum height for magma blocks |
| magma-block-max-height | 53 | 37 | Maximum height for magma blocks |