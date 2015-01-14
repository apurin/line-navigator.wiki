### LineNavigator
[LineNavigator](https://github.com/anpur/client-line-navigator/wiki/LineNavigator-API) is a simple class, which allows you to work with any text files.
Features are:
- Read whole file line by line
- Read random line by index (each access saves milestone info to optimize future ones)
- Find lines matching regular expression starting from index
- Finding all lines, matching regular pattern

### FileNavigator
[FileNavigator](https://github.com/anpur/client-line-navigator/wiki/FileNavigator-API) is a wrapper for LineNavigator to work with HTML5 files locally, right in clients browser.
Features are:
- All features of LineNavigator
- Get % of file processed for every operation
- Get file size

FileNavigator requires HTML5 support, [check, which browsers support it](http://caniuse.com/#feat=fileapi).

### Check it out
Try it in [jsFiddle](http://jsfiddle.net/3hmee6vb/). Clone [demo page folder](https://github.com/anpur/client-line-navigator/tree/master/demo), to see, how it works.