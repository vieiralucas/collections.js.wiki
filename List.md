### Import
```javascript
// ES2015
import { List } from 'collections.js';

// CommonJS
var List = require('collections.js').List;
```

### Initialization
```javascript
const fib = new List(0, 1, 1, 3);
```

### .head
Gets the head of the list; a.k.a. first element
```javascript
const fib = new List(0, 1, 1, 3);
fib.head // => 0

// head will be null for an empty list
new List().head // => null
```

### .tail
Gets the tail of the list
Tail is another List without the head
```javascript
const fib = new List(0, 1, 1, 3);
const tail = fib.tail; // => List(1, 1, 3)
```

### .add(element)
Adds an element to the end of the list.

```javascript
const fib = new List(0, 1, 1, 3);
fib.add(5); // => List(0, 1, 1, 3, 5)

// Add returns the list itself, so you can chain add calls
fib.add(8).add(13); // => List(0, 1, 1, 3, 5, 8, 13)
```