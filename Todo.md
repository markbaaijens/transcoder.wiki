(*estimated effort*)  

# Todo
* #7 (5) make all tests (really) idempotent & independent of flac-source 
* #8 (13) add all missing tests, see https://github.com/markbaaijens/transcoder/wiki/Missing-tests
* #9 (2) sort all file and directory operations by name
* #18 (3) [Refactoring](https://github.com/markbaaijens/transcoder/issues/18#issue-774500617)
* #14 (1) improve help on mp3-bitrate (show range instead of steps)
* #15 (3) bug: when changing one source-file, cover is not updated when transcoding; 
  * immediately embed cover on transcoding by incorparating copyCoverFiles() into transCodeFiles(); combine with 'minimizing traversing file tree'
* #16 (3) enhance performance by minimizing traversing file tree (see #15)
* #18 (3) extract album art (cover.jpg) from audiofile when not present
* #19 (2) detect installed components on first run

# Discussion
* (2) remove dependency on lock file (instead, check if process is running with 'ps')
  * show message when transcoder is in use
* (2) show progress (verbose = 1): "(action) [Directory]"; do NOT log to logfile
  * action = transcoding | embedding cover-art | cleanup
* (2) create lossy folder when folder does not exist; when not succeeding, exit
* (5) incorparate dr14 measuring; add to album-tag [DRxx]

# Done
* MvD (1) remove message '- file transcoded'
* MvD (1) bug: when changing one source-file, cover is not updated when transcoding;
  * quick fix: delete cover in transcoded tree (see below for structural solution)
* DK (1) use pip3 as an alternative (not as a replacement) of apt for loading python package python3-mutagen (readme file)
* MvD (1) shorten message when embedding image (2x);
  * Rename 'Copy cover files to lossy tree' => 'Embed cover-art to transcoded files'
* MvD (1) remove warnings in code
* DK (1) check if unexpected errors are logged
* MvD (1) note in readme: transcoder does NOT detect mp3 bitrate nor ogg quality level
* MvD (1) remove lockfile when exiting prematurely
* MvD (1) rename mtranscoder.log => transcoder.log (modify existing tests/documentation)
* DK (1) do not log to file when lockfile is found (just print to terminal if verbose = 1)l maybe just change the message, something like "Starting transcoder. But....
* MvD (1) counter for files where cover file is embedded
* MvD (1) correct exit level = 0 when ending without errors
* DK (1) example in readme: transcode simultaneously to mp3 AND ogg
