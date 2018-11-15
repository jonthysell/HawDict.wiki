You'll need:

1. A Windows (Vista/7/8/8.1/10) PC with .NET 4.5
2. The [Latest HawDict Release](https://github.com/jonthysell/HawDict/releases/latest)

Download and extract the HawDictBinaries zip file into a folder.

Now the quickest way to run HawDict is to just double-click on HawDict.exe. This will create the dictionary files directly in the current folder.

If you'd rather create the dictionary files in a different folder, you can also run HawDict.exe from a command prompt and pass the folder you want as the argument. Ie: `HawDict.exe "path\to\folder"`. HawDict will create the folder if necessary.

It only takes a couple minutes to build the dictionaries, though it will take longer the first time as HawDict needs to download the source data first. HawDict caches this (relatively large) raw data as `*.html.tmp` files to speed up dictionary creation in the future.

The end result will be several sub-folders (one per source dictionary) with the created dictionary files. The files will be named according to the direction of the translation (Hawaiian to English or English to Hawaiian) and can be of the following types:

 * `*.clean.txt`: simple tab-delimited text file of terms and definitions
 * `*.dict.xdxf`: XDXF structured XML file
 * `*.StarDict.*`: StarDict-formatted binary files
 * `*.html.tmp`: temporary file with the raw source data (helps reduce bandwidth usage)