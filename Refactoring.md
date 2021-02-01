* <strike>#1 MvD rename all variable names to camelCase</strike>
* <strike>#2 MvD rename all function names to PascalCase</strike>
* <strike>#3 MvD eliminate equal calls to transCodeFile in transCodeFileCheck</strike>
* <strike>#4 MvD eliminate transCodeFileCheck, move to calling code</strike>
* <strinke>#5 MvD eliminate raw-parameter in log() function; move to separate function compactPathName</strike>
* #6 eliminate forceConsole-parameter in log() function; move this code (print...) to main code

***

* #7 rename copyCoverFiles to embedCoverArt (also update log-text)
     - Is "Cover" niet te verwarrend met covernummer? Refactor suggestie: Cover => AlbumArt
* #8 make use of function main()
* #9 indentation 4 spaces
* #10 remove all unneeded comments
* #11 restructure if-structure around variable copyFile: do not use else (from if)
