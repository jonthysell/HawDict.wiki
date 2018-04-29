You'll need:

1. A Windows PC
2. The HawDict.exe binary and its supporting files

Right now there is no binary release of HawDict, so you'll need to [build it from source](BuildHawDict).

Once you have the HawDict.exe binary, the simplest way to run HawDict is to just double-click on HawDict.exe. This will create the dictionary files directly into the current folder.

If you'd rather create the dictionary files in a different folder, you can also run HawDict.exe from a command prompt and pass the folder you want as the argument. IE: `HawDict.exe path\to\folder`. HawDict will create the folder if necessary.

It only takes a couple minutes to build the dictionaries, though it will take longer the first time as HawDict needs to download the source data first. HawDict caches this (relatively large) raw data in the `*.html.tmp` files to speed up dictionary creation in the future.

The end result will be several sub-folders (one per source dictionary) with the created dictionary files. The files will be named according to the direction of the translation (Hawaiian to English or English to Hawaiian) and can be of the following types:

 * `*.clean.txt`: a simple tab-delimited text file of terms and definitions
 * `*.dict.xdxf`: an XDXF structured XML file
  * `*.StarDict.*`: the StarDict formatted binary files
 * `*.html.tmp`: a temporary file with the raw source data (helps reduce bandwidth usage)