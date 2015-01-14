LineNavigator class doesn't know how to read and decode files to be reusable in different scenarios (line client side, Node.js, etc.). That's why you need to inject them into constructor.

# constructor
`function LineNavigator(readChunk, decode, options) { ... }`
So you need to inject two simple functions into constructor:
`readChunk = function( offset, length, callback(err, buffer, bytesRead) )`
`decode = function( buffer, callback(text) )`
`options = {`
       `milestones: [],         // optional: array of milestones, which can be obtained by getMilestones() method and stored to speed up random reading in future`
       `chunkSize: 1024 * 4,    // optional: size of chunk to read at once`
`}`


# readSomeLines : Reads optimal number of lines
`function( index, callback(err, index, lines, eof) ) { ... }`

# readLines : Reads exact amount of lines
`function( index, count, callback(err, index, lines, eof) )  { ... }`

# find : Finds next occurrence of regular expression starting from given index
`function( regex, index, (err, index, match) ) { ... }`
match is an object with following structure: `match = {offset, length, line}` 
where offset and length belong to match inside line.

# findAll : Finds limited number of lines, matching regular expression starting from given index
`function( regex, index, limit, callback(err, index, limitHit, results) ) { ... }`
result is an array of objects with following structure `{index, offset, length, line}`
where offset and length belong to match inside line.