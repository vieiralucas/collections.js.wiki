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
Gets the head of the List; a.k.a. first element
```javascript
const fib = new List(0, 1, 1, 3);
fib.head // => 0

// head will be null for an empty List
new List().head // => null
```

### .tail
Gets the tail of the List
Tail is another List without the head
```javascript
const fib = new List(0, 1, 1, 3);
const tail = fib.tail; // => List(1, 1, 3)
```

### .length
Gets the length of the List
```javascript
const fib = new List(0, 1, 1, 3);
const length = fib.length; // => 4
```

### .push(element)
Adds an element to the end of the List.

```javascript
const fib = new List(0, 1, 1, 3);
fib.add(5); // => List(0, 1, 1, 3, 5)

// Add returns the List itself, so you can chain add calls
fib.add(8).add(13); // => List(0, 1, 1, 3, 5, 8, 13)
```

### .toArray()
Converts the List to an Array
```javascript
const fib = new List(0, 1, 1, 3);
fib.toArray(); // => [0, 1, 1, 3, 5]
```

## Static methods

### List.fromArray(arr);
Creates a List from the array elements

```javascript
const arr = [0, 1, 1, 3);
const fib = List.fromArray(arr); // => List(0, 1, 1, 3)
```

### List.toArray(list);
Converts a List into an javascript Array

```javascript
const fib = new List(0, 1, 1, 3);
const arr = List.toArray(fib); // => [0, 1, 1, 3]
```