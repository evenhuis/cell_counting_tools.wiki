This script processes sets of images taken on an automated Nikon microscope to

* calculate cell concentration
* quantity the size and shape
* filter cells based on size, shape.

There are 3 macros in the script:

### calibrate cell_count: 
This allows you to set the parameters of the script interactivily to see if the parameters are set correctly.  This must be run before the other macros can be run.  The setting will apply to all `.nd2` files in this directory.  Help on the meaning of the parameters can be found here.

### perform_cell_count:
Processes multiple fields of views from an `.nd2` file using the parameters set by `calibrate cell_count`.  This script is run on and _FILENAME_.nd2 produces two output files, 

* _FILENAME_\_cell\_counts.txt : 
* _FILENAME_\_cell\_sizes.txt

## FAQ

1. [[Installation]]

2. [[Parameters.md]]

