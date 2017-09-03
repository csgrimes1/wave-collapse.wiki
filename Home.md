### About

ECMAScript has progressed from a sketchy language with strange variable scoping to a rich ecosystem that nurtures functional programming. Its untyped nature makes it easy to handle lists without _generics_, and I'm often surprised at how infrequently type conversion causes errors in my code.

A note on terminology: there are many terms I could use to describe collections of values. Some have precise mathematical meanings, such as _set_. Others, like _collection_ are more generic. I'm going to use the simple term _list_ to designate these collections of items. I'll use the term _sequence_ to designate list-like semantics calculated on the fly.

The introduction of _generators_ moved the language forward in capability. Generators are _lazy_ - that is, they do not emit a list element until a consumer asks for it. This is the analogy behind the name _wave-collapse_, since a quantum object does not collapse into a measurable state until an observer attempts to measure it. Generators in ECMAScript are questionably _functional_ since they generally rely on mutability (see _figure 1_), but pragmatists may accept small, isolated use of mutation. In fact, this library does use mutation, hiding it away so that it is not necessary for the library's users to be anything but immutable.

```
function *gen () {
  for (let i = 1; ; i++) {
    yield i;
  }
}
```
_Figure 1: mutability in a generator_

I gave consideration to writing an immutable generator pattern using pseudo-tail recursion. I thought this to be out of scope and worthy of its own library. This could be future work, or the ECMAScript standard may beat me to it!

Generators, once again, make lazy iteration possible as a language feature. However, many of the goodies that come along with lazy iteration are missing. The _map_, _reduce_, and _filter_ operations provide immutable transformations of _Array_ instances, but they are not supported at a lower level. This lower level I refer to is the _Iterator_ interface. The _wave-collapse_ API implements a _mixin_ around any _Iterable_ or _Iterator_ to support features present in other languages, such as _flatten_, _skip_, _take_, and the previously mentioned _transformer_ methods.

In addition to lack of _transformer_ methods for _Iterator_s, ECMAScript also lacks any way to consume lists or sequences of _Promises_ in a series pattern. The `for(item of list)` and `Array.from()` semantics operate in a series, but they are synchronous. The _wave-collapse_ library introduces a familiar, monadic semantic to start consumption of lists and sequences, and it can consume either synchronously or asynchronously.

```javascript
> waveCollapse.iterateOver([Promise.resolve(1), Promise.resolve(2), Promise.resolve(3)])
  .map(x => 2 * x)
  .reduce(waveCollapse.toArray)
  .then(result => console.log('result:', result));
//console output:
> result: [ 2, 4, 6 ]
```
_Figure 2: asynchronous iteration_

The _map_ and _filter_ methods over an _Iterator_ provide a solution for [_list comprehension_](https://en.wikipedia.org/wiki/List_comprehension). The Scala language's _for_ semantic takes comprehensions a step further. It allows you to apply comprehension semantics over all combinations of two or more lists.

```javascript
> waveCollapse.combinations(['a','b','c'])
  .with([1,2,3,4])
  .filter((letter,number) => number % 3 !==0)
  .reduce(waveCollapse.toArray)
  .then(result => console.log('result:', result));
//console output:
result: [ [ 'a', 1 ],
  [ 'a', 2 ],
  [ 'a', 4 ],
  [ 'b', 1 ],
  [ 'b', 2 ],
  [ 'b', 4 ],
  [ 'c', 1 ],
  [ 'c', 2 ],
  [ 'c', 4 ] ]
```
_Figure 3: combinations_