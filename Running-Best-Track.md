# Running Best Track

### Installation
After following the installation instructions provided [here](https://github.com/arkweather/BestTrack/wiki/Running-Best-Track/wiki), you will have two new files in the bin directory of your python distribution:  `besttrack` and `besttrack.config`.  These files allow you to run Best Track as a stand-alone script directly from terminal.  To ensure the program was installed correctly, run

    bash$ besttrack

from any directory.  You should receive `error: too few arguments` if the program is installed correctly.  If you receive a `Command not found` error, ensure the bin directory of your python distribution is included in your .bashrc file.  If you continue to receive the error, manually browse to the bin directory of your python distribution and verify the files exist.  If you are unable to locate `besttrack` and `besttrack.config`, check that you installed Best Track with the version of pip associated with your python distribution by running 

    bash$ which pip

The output should match the directory of your python distribution.

