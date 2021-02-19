# To Do
* #10 Remove all unneeded comments (team programming)

# Discussion
* Eliminate raw-parameter in log() function; move to separate function compactPathName (existing commit is not useable)
* Eliminate forceConsole-parameter in log() function; move this code (print...) to main code
## Suggestion
* Change LogFileName() to ternary condition => def LogFileName(): return '' if logDir != '' else os.path.join(logDir,  constLogFileName)

# Done
* MvD rename all variable names to camelCase
* MvD Rename all function names to PascalCase
* MvD Eliminate equal calls to transCodeFile in transCodeFileCheck
* MvD Eliminate transCodeFileCheck, move to calling code
* MvD Optimize if-statements (combine to 'or')
* MvD Restructure if-structure around variable copyFile: do not use else (from if)
* MvD Rename copyCoverFiles to embedAlbumArt (also update log-text); rename 'cover art' to 'album art'
* MB Make use of function main()
* MB Indentation 4 spaces