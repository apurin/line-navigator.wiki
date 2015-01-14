LineNavigator class doesn't know how to read and decode files to be reusable in different scenarios (line client side, Node.js, etc.). That's why you need to inject them into constructor.

### **constructor**
`function LineNavigator(readChunk, decode, options) { ... }`

You need to inject two simple functions into constructor:
- Reading file chunks: `readChunk = function( offset, length, callback(err, buffer, bytesRead) )`
- Decoding byte chunks: `decode = function( buffer, callback(text) )`
- Other settings:
```
options = {
	milestones: [],         // optional: array of milestones, which can be obtained by getMilestones() method and stored to speed up random reading in future
	chunkSize: 1024 * 4,    // optional: size of chunk to read at once
}
```

### readSomeLines()
`function( index, callback(err, index, lines, eof) ) { ... }` Reads optimal number of lines.

### readLines()
`function( index, count, callback(err, index, lines, eof) )  { ... }` Reads exact amount of lines.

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