(*estimated effort*)[*actual effort after execution*]  
$(effort) = open for discussion
* <del>(1)[1] remove message '- file transcoded' </del>
* MvD - (1)[1] bug: when changing one source-file, cover is not updated when transcoding;
  * quick fix: delete cover in transcoded tree (see below for structural solution)
* (1) use pip as an alternative (not as a replacement) of apt for loading python package python3-mutagen
* MvD - (1)[2] shorten message when embedding image (2x); 
  * Rename 'Copy cover files to lossy tree' => 'Embed cover-art to transcoded files'
* (1) remove warnings in code
* (1) check if unexpected errors are logged
* MvD - (1)[1] note in readme: transcoder does NOT detect mp3 bitrate nor ogg quality level
* <del>MvD - (1)[1] remove lockfile when exiting prematurely
  * MvD - (3) atexit toepassen: https://docs.python.org/3/library/atexit.html</del>
* MvD - (1)[1] rename mtranscoder.log => transcoder.log (modify existing tests/documentation)
* DK - $(1) do not log to file when lockfile is found (just print to terminal if verbose = 1)l maybe just change the message, something like "Starting transcoder. But....
* <del>MvD - (1)[1] counter for files where cover file is embedded</del>
* <del>MvD - (1)[1] correct exit level = 0 when ending without errors</del>
* (2) make all tests (really) idempotent & independent of flac-source 
* (3) add all missing tests, see https://github.com/markbaaijens/transcoder/wiki/Missing-tests
* (2) sort all file operations by name
* $(2) show progress (verbose = 1): "(action) [Directory]"; do NOT log to logfile
  * action = transcoding | embedding cover-art | cleanup
* $(2) create lossy folder when folder does not exist; when not succeeding, exit
* (3) refactoring
  * eliminate equal calls to transCodeFile in transCodeFileCheck 
  * eliminate transCodeFileCheck 
  * eliminate raw-parameter in log() function 
  * rename copyCoverFiles to embedCoverArt (also update log-text)  
    * Is "Cover" niet te verwarrend met covernummer? Refactor suggestie: Cover => AlbumArt
* (2) remove dependency on lock file (instead, check if process is running with 'ps')
  * show message when transcoder is in use
* (1) improve help on mp3-bitrate (show range instead of steps)
* (3) bug: when changing one source-file, cover is not updated when transcoding; 
  * immediately embed cover on transcoding by incorparating copyCoverFiles() into transCodeFiles(); combine with 'minimizing traversing file tree'
* (3) enhance performance by minimizing traversing file tree
* $(5) incorparate dr14 measuring; add to album-tag [DRxx]
* (3) extract album art (cover.jpg) from audiofile when not present
* (2) detect installed components on first run