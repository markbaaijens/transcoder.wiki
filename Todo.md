(*estimated effort*)  
$ = open for discussion

# Todo
* #7 (5) make all tests (really) idempotent & independent of flac-source 
* #8 (13) add all missing tests, see https://github.com/markbaaijens/transcoder/wiki/Missing-tests
* #9 (2) sort all file and directory operations by name
* #12 (3) refactoring
  * rename all variable names to a yet to set standard
  * rename all function names (if needed) to a yet to set standard
  * eliminate equal calls to transCodeFile in transCodeFileCheck 
  * eliminate transCodeFileCheck 
  * eliminate raw-parameter in log() function 
  * rename copyCoverFiles to embedCoverArt (also update log-text)  
    * Is "Cover" niet te verwarrend met covernummer? Refactor suggestie: Cover => AlbumArt
  * make use of function main()
  * indentation 4 spaces
  * remove all unneeded comments
* #14 (1) improve help on mp3-bitrate (show range instead of steps)
* #15 (3) bug: when changing one source-file, cover is not updated when transcoding; 
  * immediately embed cover on transcoding by incorparating copyCoverFiles() into transCodeFiles(); combine with 'minimizing traversing file tree'
* #16 (3) enhance performance by minimizing traversing file tree (see #15)
* #18 (3) extract album art (cover.jpg) from audiofile when not present
* #19 (2) detect installed components on first run

# Discussion
* #13 $(2) remove dependency on lock file (instead, check if process is running with 'ps')
  * show message when transcoder is in use
* #10 $(2) show progress (verbose = 1): "(action) [Directory]"; do NOT log to logfile
  * action = transcoding | embedding cover-art | cleanup
* #11 $(2) create lossy folder when folder does not exist; when not succeeding, exit
* #17 $(5) incorparate dr14 measuring; add to album-tag [DRxx]

# Done
* <del>MvD (1) remove message '- file transcoded' </del>
* <del>MvD #1 (1) bug: when changing one source-file, cover is not updated when transcoding;</del>
  * <del>quick fix: delete cover in transcoded tree (see below for structural solution)</del>
* <del>DK #2 (1) use pip3 as an alternative (not as a replacement) of apt for loading python package python3-mutagen (readme file)</del>
* <del>MvD #3 (1) shorten message when embedding image (2x);</del> 
  * <del>Rename 'Copy cover files to lossy tree' => 'Embed cover-art to transcoded files'</del>
* <del>MvD #4 (1) remove warnings in code</del>
* <del>DK #5 (1) check if unexpected errors are logged</del>
* <del>MvD #6 (1) note in readme: transcoder does NOT detect mp3 bitrate nor ogg quality level</del>
* <del>MvD - (1) remove lockfile when exiting prematurely</del>
* <del>MvD - (1) rename mtranscoder.log => transcoder.log (modify existing tests/documentation)</del>
* <del>DK - $(1) do not log to file when lockfile is found (just print to terminal if verbose = 1)l maybe just change the message, something like "Starting transcoder. But....</del>
* <del>MvD - (1) counter for files where cover file is embedded</del>
* <del>MvD - (1) correct exit level = 0 when ending without errors</del>
* <del>DK #20 (1) example in readme: transcode simultaneously to mp3 AND ogg</del>
