# Best Track API

## btengine
BTEngine is the meat of the Best Track code.  This class offers functions to calculate path trajectories and determine the best tracks from a collection of geotemporal objects.  The primary functions are detailed below.

### __init__
    def __init__(self, stormCells, mainIters = 5, breakIters = 3, bufferDist = 10, bufferTime = 11, joinTime = 16, 
		joinDist = 50, minCells = 3, dates = [0], startTime = None, endTime = None, mapResults = False, 
		bigData = False, output = False, fType = '', outDir = '', outType = False)

Constructor for the best track engine.  This instantiates all user parameters required for the class methods.
	
Parameters:

    stormCells : Dictionary
        Full dictionary of all stormCells in the dataset

    mainIters : int
        Default 5
        The number of times the whole process is run on the data

    breakIters : int
        Default 3
        The number of times the breakup process is run per main iteration

    bufferDist : int
        Default 10 (km) 
        The distance threshold to use when associated cells with a track

    bufferTime : int
        Default 11 (minutes)
        The time threshold to use when associated cells with a track

    joinTime : int
        Default 16 (minutes)
        The time threshold to use when joining two tracks

    joinDist : int
        Default 50 (km)
        The distance threshold to use when joining two tracks

    minCells : int
        Default 3
        The minimum number of cells required to be in a single track

    dates : List
        List containing all dates (datetime objects) to be processed.
        If not bigData, this can be left at the default value of [0]

    startTime : datetime
        datetime object with the start of the processed time range
        Only required if not in bigData mode

    endTime : datetime
        datetime object with the end of the processed time range
        Only required if not in bigData mode

    mapResults : Bool
        Set True to plot the results of the BestTrack calculations.
        Requires user interaction!

    bigData : Bool
        Set True if handling very large datasets.  Recommended if more than
        50,000 cells are being processed at once.  See Running Best Track for 
        more info.

    output : Bool
        Set True to generate output files as specified in Running Best Track

    fType : String
        The type of the input data: segmotion (.xml),
        probsevere (.ascii), or ryan (.data).  See Running Best Track for 
        more details

    outDir : String
        Filepath where the files will be saved

    outType : Bool
        Will produce a file for every timestep if set to True.  See Running
        Best Track for more info.

Example:

    from besttrack import btengine
    
    bt = btengine(stormCells, mainIters, breakIters, bufferDist, bufferTime, joinTime,
	           joinDist, minCells, dates, startTime, endTime, mapResults, bigData, 
        	   output, fType, outDir, outType)

### calculateBestTrack
    def calculateBestTrack(self)

Takes a dictionary of storm cells and merges them into a series of optimal track.  The data undergoes 3 processes per iteration.  First cells are broken up into first-guess track groupings.  These tracks are then joined with each other as necessary, and finally any temporal ties between individual cells are resolved.  The process is repeated as many times as specified by the user.
		
Returns:

    List
        List containing the modified stormCells and stormTracks dictionaries

Example:

    bt.calculateBestTrack()

### theil_sen_single

    def theil_sen_single(self, track)

Computes the Theil-Sen fit for a single storm track.  See theil_sen_batch() for more detail.

Parameters:

    track : Dictionary
        The value of a single track within the storm track dictionary

Returns:

    Dictionary
        A storm track dict value with updated items for the provided track

Example:

    bt.theil_sen_single(stormTracks[0])

### theil_sen_batch

    def theil_sen_batch(self, stormTracks)

Computes the Theil-Sen fit for each storm track.

Sources: 

http://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.theilslopes.html

https://en.wikipedia.org/wiki/Theil%E2%80%93Sen_estimator

Parameters:

    stormTracks : Dictionary
        A dictionary of track IDs each containing associated storm cells with Lat, Lon, X, Y, and    
        datetime params {'ID':{['x', 'y', 'lat', 'lon', 'times', 'track']}}

Returns:

    Dictionary
        stormTracks modified with new values 'u', 'v', 't0', 'tend', 'x0', 'y0', 'xf', 'yf'

Example:

    bt.theil_sen_batch(stormTracks)
