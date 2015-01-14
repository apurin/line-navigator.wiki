FileNavigator is specially created wrapper of LineNavigator to work with [HTML5 File](http://dev.w3.org/2006/webapi/FileAPI/#file) objects.

### **constructor**
`function FileNavigator (file) { ... }` Just provide file

### readSomeLines()
`function( index, callback(err, index, lines, eof, progress) ) { ... }` Reads optimal number of lines.

In addition to LineNavigator callback, FileNavigator provides `progress` in %.

### readLines()
`function( index, count, callback(err, index, lines, eof, progress) )  { ... }` Reads exact amount of lines.

In addition to LineNavigator callback, FileNavigator provides `progress` in %.

### find()
`function( regex, index, callback(err, index, match) ) { ... }` Finds next occurrence of regular expression starting from given index.
- `match` is an object with following structure: `match = {offset, length, line}` 
- `offset` and `length` belong to match inside line

### findAll()
`function( regex, index, limit, callback(err, index, limitHit, results) ) { ... }` Finds limited number of lines, matching regular expression starting from given index.
- `results` is an array of objects with following structure `{index, offset, length, line}`
- `offset` and `length` belong to match inside line

### getMilestones() 
`function()` Returns milestones, which can be saved and then reused while creating new navigator by assigning them to `options.milestones`

### getSize()
`function( callback(size) )` Returns size of file in bytes.