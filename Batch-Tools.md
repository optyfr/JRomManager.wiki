# Dir Updater
![Dir Updater](https://raw.githubusercontent.com/optyfr/JRomManager/master/JRomManager/doc/BatchTools_DirUpdater.png)

Permit to update multiple destination directories each corresponding to a dat/xml file  

To use it, do the following:
1. You must at least set one source directory containing updates (ROMs or whatever)  
1. Then use drag and drop on table columns to set the source dat and destination directory to update,   (repeat for each dat or drop multiple entries at the same times)
1. Choose a preset mode using context menu on each dat (or select all dats then choose preset)
1. Select or unselect "dry-run" mode
1. Press start
1. wait until the end

You can also drop a directory of dat, but you will have to drop a directory containing subdirectories with same name than each dat files, so that /src/cpc.xml correspond to /dst/cpc/

To simulate fixing, just select "dry run" mode before pressing "Start" and it will tell the supposed percentage of completion  
Unselecting the "dry run" mode then press "Start" button will effectively fix your destination directories

# Torrent Check
![Torrent Check](https://raw.githubusercontent.com/optyfr/JRomManager/master/JRomManager/doc/BatchTools_TrntChk.png)