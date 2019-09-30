usage: jrm.JRomManagerCLI  
 -f,--file <arg>    Input file  
 -i,--interactive   Interactive shell  


**cd**: Change current profile directory  
**pwd**: Show current profile directory  
**set**: Get or set a property variable for substitution later  
**ls**, **list**, **dir**: List current profile directory  
**rm**, **del**: rm [-r] file_or_directory  
                Remove a file or a directory, if flag -r or --recursive it will delete non empty directory recursively  
**md**, **mkdir**: md,mkdir [-p] new_directory  
                create a new directory (and all its parents if -p is set)  
**quiet**: set quiet mode (mostly no outputs except errors and warnings)  
**verbose**: restore verbose mode after a quiet  
**prefs**, **env**: List all prefs (no arg), or show a specific pref (1 arg), or set a pref (2 args)  
**load**: Load a profile  
**settings**, **set**: List all profile settings (no arg), show a specific profile setting (1 arg), or set a profile setting (2 args)  
**scan**: Start a scan (profile must be loaded)  
**scanresult**, **scanresults**: Show scan result  
**fix**: Start to fix (after a scan)  
**dirupdater**, **dirupd8r**: dirupdater subcmd [args]  
                Query, configure, and start dirupdater batch processor  
**torrentchecker**, **trntchk**: trntchk subcmd [args]  
                Query, configure, start torrentcheck batch processor  
**compressor**, **compress**: compress -c compressor [-f|--force] file_or_directory  
                Compress a file or complete folder using ZIP, TZIP, SEVENZIP compressor format  
**exit**, **quit**, **bye**: Exit program  
**help**, **?**: Show this help  
