**Denizence** is a GUI for Residence users!  
This script requires both *Depenizen* and *PlaceHolderAPI* to be installed on your server.  
It also requires Residence, I guess.

Denizence offers buttons for changing:

- Messages
- Flags
- Size
- Subzones
- Market Functions

To use denizence, check that PlaceholderAPI is installed and drop the script into your Scripts folder.  
The menu is accessed in game with **/res menu** while administrative functions are performed through **/denizence**.  
The GUI will initialize on your next reload, and will create an editable file in `/Plugins/Smellycraft/denizence.yml` for you to customize.  
The script will automatically detect your chosen Selection Tool, but if you have a custom setup just enter the scriptname in place of the material.  
Permissions are hard-coded to residence.admin for `/denizence reload`.

### Commands:
- `/denizence reload` - re-read the config file and reload scripts.
- `/denizence update` - check for updates
- `/denizence save` - immediately save settings to disk

### Permissions
- `denizence.use` - *required for any type of usage*
- `residence.admin` - *reload, update, or change settings*

### Download
[Get Denizence](https://raw.githubusercontent.com/smellyonionman/smellycraft/master/sc_denizence.dsc)