(*estimated effort*)  

# Todo
* #4 MvD (3) [Refactoring](https://github.com/markbaaijens/transcoder/wiki/Refactoring)
* #9 (2) Bug: refactor given_all_files_when_delete_source_file_then_delete_lossy_file (do not delete existing flac-file)
* #5 (1) improve help on mp3-bitrate (show range instead of steps)
* #6 (3) bug: when changing one source-file, cover is not updated when transcoding; immediately embed cover on transcoding by incorparating copyCoverFiles() into transCodeFiles() by calling UpdateCoverMp3(lossyFileFullFileName, lossyCoverFullFileName) if lossyCoverFullFileName exists; beware, existing test may fail
* #8 (3) extract album art (cover.jpg) from audiofile when not present


# Backlog
* (1) bug: embed and copy cover.jpg when size has changed
* (2) remove dependency on lock file (instead, check if process is running with 'ps')
* (2) show progress (verbose = 1): "(action) [Directory]"; do NOT log to logfile
  * action = transcoding | embedding cover-art | cleanup
* (2) create lossy folder when folder does not exist; when not succeeding, exit
* (5) incorparate dr14 measuring; add to album-tag [DRxx]
* (2) detect required components on first run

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
* MvD (5) make all tests (really) idempotent & independent of flac-source
* DK (1) bug: missing newlines in readme 
* DK (1) check whether all necessary tools for testing are mentioned in readme.md (e.a. ffmpeg)
* DK (1) switch OK/Fail with parameter in test results
* MVD (13) add all missing tests, see https://github.com/markbaaijens/transcoder/wiki/Missing-tests
* MvD (2) sort all file and directory operations by name
