# To Do
* #2 DK Rename all function names to PascalCase (existing commit)
* #3 DK Eliminate equal calls to transCodeFile in transCodeFileCheck (existing commit)
* #4 DK Eliminate transCodeFileCheck, move to calling code (existing commit)
***
* #12 Optimize cleanupLossyTree (duplicate code)
* #13 Optimize if-statements (combine to 'or')
* #7 Rename copyCoverFiles to embedCoverArt (also update log-text)
     - Is "Cover" niet te verwarrend met covernummer? Refactor suggestie: Cover => AlbumArt
* #8 Make use of function main()
* #9 Indentation 4 spaces
* #10 Remove all unneeded comments
* #11 Restructure if-structure around variable copyFile: do not use else (from if)

# Discussion
* MvD Eliminate raw-parameter in log() function; move to separate function compactPathName (existing commit is not useable)
* Eliminate forceConsole-parameter in log() function; move this code (print...) to main code

# Done
* #1 MvD rename all variable names to camelCase