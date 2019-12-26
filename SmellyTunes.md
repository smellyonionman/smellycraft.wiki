With SmellyTunes, your players can use MIDI files **just like any other** Music disc.  
No caveats!  As long as your music disc has the correct NBT data, it'll work like a charm.  
Some options are provided to spice things up a little, such as volume-by-redstone-power.  
I have a strong feeling this will be my most enjoyed plugin, and I certainly hope you do!

*SmellyTunes is in late Beta and may have unexpected results.  Please inform me with a ticket!*

### Commands:
- `/smellytunes reload` - re-read the config file and reload scripts.
- `/smellytunes update (enable|disable)` - check for updates or toggle hourly checks
- `/smellytunes enable` - set frequency of display updates
- `/smellytunes disable` - set maximum number of HUDs rendered per player
### Permissions:
- `smellytunes.use` *allows use of custom discs in jukeboxes*
- `smellytunes.bypass` *allows player to bypass server song limit*
- `smellytunes.admin` *allows use of /smellytunes commands*

### Music Discs
Your music discs will need to be registered as [Item Scripts](https://one.denizenscript.com/denizen/lngs/item%20script) in the following format:
```
    type: item
    debug: false
    display name: "<&a>Pokemon"
    material: i@music_disc_chirp[**nbt=smellytunes/TVThemes/Pokemon.mid**;flags=HIDE_POTION_EFFECTS]
    lore:
    - <&9>Television
```
Only the portion shown in bold will affect how your disc is treated by SmellyTunes.  You could even give them recipes.  
It is important to note that `smellytunes` is the NBT key, and `TVThemes/Pokemon.mid' is its value.  
Do not confuse the key and its value as one file path, it merely resembles one.  
The filename is inferred starting from the path specified in your `/plugins/Smellycraft/smellytunes.yml` config file.

### Download
[Download SmellyTunes](https://raw.githubusercontent.com/smellyonionman/smellycraft/master/sc_smellytunes.dsc)