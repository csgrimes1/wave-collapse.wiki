### Example

This example illustrates the order of operations in lazy versus greedy iteration:

```javascript
'use strict';

class Counter {
    constructor (messageTag) {
        this.count = 0;
        this.messageTag = messageTag;
        console.log(`--------Hearken, for alas we begin ${messageTag} iteration.`);
    }

    next () {
        console.log(this.messageTag, 'emitting:', this.count);
        return this.count++;
    }
}

const LENGTH = 5;

function *lazyStyle () {
    let counter = new Counter('LAZY');
    for (let i = 0; i < LENGTH; i++) {
        yield counter.next();
    }
}

function greedyStyle () {
    let counter = new Counter('GREEDY');
    let ar = [];
    for (let i = 0; i < LENGTH; i++) {
        ar.push(counter.next());
    }
    return ar;
}

const listBuilders = [lazyStyle, greedyStyle];

listBuilders.forEach((listBuilder) => {
    for (const item of listBuilder()) {
        console.log('consumed item:', item);
    }
    return true;
});
```

And the output:

```bash
$ node lazy-vs-greedy.js 
--------Hearken, for alas we begin LAZY iteration.
LAZY emitting: 0
consumed item: 0
LAZY emitting: 1
consumed item: 1
LAZY emitting: 2
consumed item: 2
LAZY emitting: 3
consumed item: 3
LAZY emitting: 4
consumed item: 4
--------Hearken, for alas we begin GREEDY iteration.
GREEDY emitting: 0
GREEDY emitting: 1
GREEDY emitting: 2
GREEDY emitting: 3
GREEDY emitting: 4
consumed item: 0
consumed item: 1
consumed item: 2
consumed item: 3
consumed item: 4
```

As you can see from the output, _lazy_ sequences emit elements "just in time", not until they are needed. Greedy iterations forces you to build a structure in memory up front, before you iterate it. Large sequences consume memory, though it's not necessarily contiguous (big blocks) in ECMAScript.

Lazy iteration shines over very long sequences. You can envision a generator running over millions of records without needing an `Array` for storage. This is an efficient way to process large amounts of data. One use case is repeating operations over a date/time range. Every time through a generator loop, you can create a date/time value as an offset of the last or starting time.

Finally, a disclaimer. The function `greedyStyle` is for illustration. Building an array in a loop is an antipattern in functional programming! If you absolutely need an array rather than a generator, then do this instead:

```javascript
const theArray = Array.from(lazyStyle());
```
