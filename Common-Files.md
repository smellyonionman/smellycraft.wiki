Each Smellycraft Plugin uses hot-pluggable task scripts, currently limited to:
- Chat/Actionbar Messages
- In-GUI Title Messages
- Update Checks
- Tab Completion

You can change these to the names of other scripts if you have your own.  
These scripts can be found in [`sc_common.dsc`](https://raw.githubusercontent.com/smellyonionman/smellycraft/master/sc_common.dsc).  
If not all of the scripts are found, the plugins will not load.  As a result, the script is considered a requirement for all Smellycraft plugins.

Each plugin checks for a list of `scripts:` defined in their config files.  If the indicated script names are not loaded, these plugins will not load either.