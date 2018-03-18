This script processes sets of images taken on an automated Nikon microscope to

* calculate cell concentration
* quantity the size and shape
* filter cells based on size, shape.

There are 3 macros in the script:

### calibrate cell_count: 
This allows you to set the parameters of the script interactively so you see that the parameters are set correctly.  This must be run before the other macros can be run. The settings are saved a text file `cell_params.txt`. 

When the scripts run they look for this file and read the settings in.  The settings will apply to all `.nd2` files in in the same directory.  Help on the meaning of the parameters can be found in the [[options]].

### perform_cell_count:
Processes multiple fields of views from an `.nd2` file using the parameters set by `calibrate cell_count`.  This script is run on and _FILENAME_.nd2 produces two output files, 

* _FILENAME_\_cell\_counts.txt : 
* _FILENAME_\_cell\_sizes.txt

### process_directory:
This run a cell for for every `.nd2` file in the directory.  If the output (`*.cell_counts.txt`) already exists then the file is skipped.  This allows the script to pickup where it left if interrupted.  

If you need to redo the counts (eg. settings have been altered)  remove the the output files and run the script again.

## FAQ

1. [[Installation]]

2. [[Options]]
