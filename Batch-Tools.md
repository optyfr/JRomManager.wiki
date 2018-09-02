_Available since v1.8_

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

Will check your destination directories against torrent files

Here is how to do:
1. Drop all the torrent you need to check on first column, either one by one, or all
1. Drop all the destination directory on the second column, either one by one, or all provided you selected in the same order than the corresponding torrent files
1. Choose the check mode
   * FILENAME will just check file name
   * FILESIZE will check file name and file size
   * SHA1 will check file names, sizes, and data using SHA1 pieces from torrent
1. Choose if you want to remove unknown files (_Available since v1.9_)
1. Choose if you want to remove wrong sized files (_Available since v1.9_)
1. Press "Start"
1. Wait until the end


