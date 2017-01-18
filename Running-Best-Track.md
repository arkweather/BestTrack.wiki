# Running Best Track

### Installation
After following the installation instructions provided [here](https://github.com/arkweather/BestTrack/wiki), you will have two new files in the bin directory of your python distribution:  `besttrack` and `besttrack.config`.  These files allow you to run Best Track as a stand-alone script directly from terminal.  To ensure the program was installed correctly, run

    $ besttrack

from any directory.  You should receive `error: too few arguments` if the program is installed correctly.  If you receive a `Command not found` error, ensure the bin directory of your python distribution is included in your .bashrc file.  If you continue to receive the error, manually browse to the bin directory of your python distribution and verify the files exist.  If you are unable to locate `besttrack` and `besttrack.config`, check that you installed Best Track with the version of pip associated with your python distribution by running 

    $ which pip

The output should match the directory of your python distribution.

### Usage

    besttrack [-h] [-i] [-s] [-t] [-bd] [-bt] [-jt] [-jd] [-mc] [-mi] [-bi] [-bg] 
              [-o] [-ts] [-m] start_time end_time
                     
        -h    --help               Show the help message and exit.
        
        -i    --input_dir          Specify the directory where the files are stored.
        
        -s    --dir_suffix         Specify the lowest level subdirectory where the 
                                   files are stored.  This is useful if files are 
                                   spread out in a hierarchy.  e.g. Use 'scale_0' 
                                   to get all files in the hierarchy cref/01/scale_0/, 
                                   cref/02/scale_0/, etc.
        
        -t    --type               The type of the input data: segmotion (.xml),
                                   probsevere (.ascii), or ryan (.data).  See INPUT 
                                   for more details.
                                                
        -bd   --buffer_dist        The distance threshold to use when associating 
                                   cells with a Theil-Sen trajectory (km).
                                                
        -bt   --buffer_time        The time threshold to use when associating cells 
                                   with a Theil-Sen trajectory (minutes).
                                                
        -jt   --join_time          The time threshold to use when joining two tracks
                                   (minutes).
                                                
        -jd   --join_dist          The distance threshold to use when joining two 
                                   tracks (km).
                                                
        -mc   --min_cells          The minimum number of cells required in a single 
                                   track.
        
        -mi   --main_iters         The number of main iterations the code will run.  
                                   More iterations may increase the likelihood of 
                                   convergence, but will also increase runtime.
                                                
        -bi   --breakup_iters      The number of breakup iterations the code will run 
                                   in a single main iteration.  More iterations may 
                                   increase the likelihood of convergence, but will 
                                   also increase runtime.

       	-bg   --big_thresh         The number of storm cells used as a threshold to 
                                   determine whether to run the code in "big data mode" 
                                   (see below).

        -o    --out_dir            Specify where the output files will be saved.
        
        -ts   --time_step          (No arguments) Flag to specify if output files will 
                                   be broken up by time step.  If used, a file will be 
                                   created for every time stamp in the data (this can 
                                   become very large if used for more than just a day or 
                                   two at a time). Default is to create one file for the 
                                   entire dataset. See OUTPUT for details.
                                                
        -m    --map                (No arguments) Flag to plot the data on a map.  This 
                                   will open a graphic in Python where you can manipulate 
                                   the display and save manually.  Note: this requires 
                                   user interaction!
                                                
        start_time                 A required parameter to specify the beginning of the 
                                   time range.  Format must be one of the following:
                                        * YYYY-MM-DD-HHmmss
                                        * YYYY-MM-DD
                                        * YYYY-MM
                                        * YYYY
                                   Example: specifying 2014 would set the start date to
                                   2014-01-01-000000
                                                
        end_time                   A required parameter to specify the end of the time
                                   range.  Format must be one of the following:
                                        * YYYY-MM-DD-HHmmss
                                        * YYYY-MM-DD
                                        * YYYY-MM
                                        * YYYY
                                   Example: specifying 2015 would set the end date to
                                   2015-01-01-000000

Example:

    $ besttrack 2013-05-20 2013-05-21 -i /cref -s scale_0 -t segmotion -m
        
This would load all .xml files from `/cref/.../scale_0` that fall between 2013-05-20-000000 and 2013-05-21-000000.  After processing the data, it would then plot the results and await user input.  Note: the plot must be closed for the process to produce the output files.

### Configuration
The default values for Best Track are located in `besttrack.config` in the bin directory of your python distribution.  You can modify these values to meet your needs without having to type in the arguments at runtime.  Note that any arguments specified at runtime will bypass the default arguments for that run.

Ensure that the `besttrack.config` file is located in the same directory as the besttrack script and that the structure of the file (blank lines, etc) remains unchanged.

### Input
Best Track is able to read in and process 3 different file formats: segmotion, probsevere, and ryan.  Following is a description of each file type and its attributes:

        Type:               segmotion
        Extension:          .xml
        Naming Convention:  YYYYMMDD-HHmmss.xml        
        
        Segmotion files are the output .xml files from w2segmotionll.  Cells are
        determined by a specified variable (cref, azshear, etc) and their lat,
        lon, lat radius, lon radius, orientation, and track (row name) are stored.
        Best Track is able to read in segmotion files regardless of what 
        variable is used to determine the cells as long as the aforementioned 
        attributes are available.
        
        Type:               probsevere
        Extension:          .ascii
        Naming Convention:  SSEC_AWIPS_PROBSEVERE_YYYYMMDD_HHmmss.ascii
        
        Probsevere files contain lat, lon, and track (row name) attributes for 
        probsevere objects (cells) in an .ascii file.  Best Track uses the provided
        lat and lon coordinates to calculate the object's centroid (used for the 
        output lat, lon) and the lat radius and lon radius.  Cell orientation is 
        output as NaN for probsevere objects.
        
        Type:               ryan
        Extension:          .data
        Naming Convention:  YYYY-MM-DD-HHmmss_...
        
        Ryan files are processed segmotion files used in the original Best Track
        MATLAB code produced by Ryan Lagerquist.  These files contain 32 lines
        of metadata followed by cell attributes, lon, x, lat, y repeating every
        5 lines for each cell.  Best Track continues to support ryan processed
        files to maintain backwards compatability with the original MATLAB code.
        
Note that the naming conventions for each file type MUST be followed for Best Track to natively read in the data!