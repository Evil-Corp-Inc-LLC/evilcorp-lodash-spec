# API Reference

This document provides detailed specifications for all public functions in the utility library.

## Table of Contents

1. [Array Functions](#array-functions)
2. [Collection Functions](#collection-functions)
3. [Date Functions](#date-functions)
4. [Function Functions](#function-functions)
5. [Lang Functions](#lang-functions)
6. [Math Functions](#math-functions)
7. [Number Functions](#number-functions)
8. [Object Functions](#object-functions)
9. [Seq Functions](#seq-functions)
10. [String Functions](#string-functions)
11. [Util Functions](#util-functions)
12. [Properties](#properties)

---

## Array Functions

### chunk

```
chunk(array, [size=1])
```

**Purpose**: Creates an array of elements split into groups of the specified length.

**Parameters**:
- `array` (Array): The array to process
- `size` (number, optional): The length of each chunk. Default: 1

**Returns**: (Array) The new array of chunks

**Behavior**:
- If `array` cannot be split evenly, the final chunk contains the remaining elements
- Size is converted to integer; values < 1 return empty array
- Returns empty array for null/undefined input

**Edge Cases**:
- `chunk([1, 2, 3], 2)` → `[[1, 2], [3]]`
- `chunk([], 1)` → `[]`
- `chunk([1, 2], 0)` → `[]`
- `chunk(null, 1)` → `[]`

---

### compact

```
compact(array)
```

**Purpose**: Creates an array with all falsey values removed.

**Parameters**:
- `array` (Array): The array to compact

**Returns**: (Array) The new array of truthy values

**Behavior**:
- Removes `false`, `null`, `0`, `""`, `undefined`, and `NaN`
- Does not modify the original array

**Edge Cases**:
- `compact([0, 1, false, 2, '', 3])` → `[1, 2, 3]`
- `compact([])` → `[]`
- `compact(null)` → `[]`

---

### concat

```
concat(array, [values])
```

**Purpose**: Creates a new array concatenating array with any additional arrays and/or values.

**Parameters**:
- `array` (Array): The array to concatenate
- `values` (...*): The values to concatenate

**Returns**: (Array) The new concatenated array

**Behavior**:
- Flattens array arguments by one level
- Does not flatten nested arrays deeply
- Non-array values are appended as-is

**Edge Cases**:
- `concat([1], 2, [3], [[4]])` → `[1, 2, 3, [4]]`
- `concat([], [])` → `[]`

---

### difference

```
difference(array, [values])
```

**Purpose**: Creates an array of values not included in the other given arrays.

**Parameters**:
- `array` (Array): The array to inspect
- `values` (...Array): The arrays of values to exclude

**Returns**: (Array) The new array of filtered values

**Behavior**:
- Uses SameValueZero for equality comparisons
- Result order is from the first array
- Only includes values from the first array

**Edge Cases**:
- `difference([2, 1], [2, 3])` → `[1]`
- `difference([1, 2], [])` → `[1, 2]`
- `difference([], [1, 2])` → `[]`

---

### differenceBy

```
differenceBy(array, [values], [iteratee=_.identity])
```

**Purpose**: Like `difference` except it accepts an iteratee to transform elements for comparison.

**Parameters**:
- `array` (Array): The array to inspect
- `values` (...Array): The arrays of values to exclude
- `iteratee` (Function|string): The iteratee invoked per element

**Returns**: (Array) The new array of filtered values

**Behavior**:
- Iteratee is invoked with one argument: (value)
- Result values are from the original array (not transformed)
- Supports iteratee shorthand

---

### differenceWith

```
differenceWith(array, [values], [comparator])
```

**Purpose**: Like `difference` except it accepts a comparator for custom equality.

**Parameters**:
- `array` (Array): The array to inspect
- `values` (...Array): The arrays of values to exclude
- `comparator` (Function): The comparator invoked per element

**Returns**: (Array) The new array of filtered values

---

### drop

```
drop(array, [n=1])
```

**Purpose**: Creates a slice of array with n elements dropped from the beginning.

**Parameters**:
- `array` (Array): The array to query
- `n` (number, optional): The number of elements to drop. Default: 1

**Returns**: (Array) The slice of array

**Behavior**:
- Returns entire array if n <= 0
- Returns empty array if n >= array.length

---

### dropRight

```
dropRight(array, [n=1])
```

**Purpose**: Creates a slice of array with n elements dropped from the end.

**Parameters**:
- `array` (Array): The array to query
- `n` (number, optional): The number of elements to drop. Default: 1

**Returns**: (Array) The slice of array

---

### dropRightWhile

```
dropRightWhile(array, [predicate=_.identity])
```

**Purpose**: Creates a slice of array excluding elements dropped from the end while predicate returns truthy.

**Parameters**:
- `array` (Array): The array to query
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (Array) The slice of array

**Behavior**:
- Predicate receives (value, index, array)
- Supports iteratee shorthand

---

### dropWhile

```
dropWhile(array, [predicate=_.identity])
```

**Purpose**: Creates a slice of array excluding elements dropped from the beginning while predicate returns truthy.

**Parameters**:
- `array` (Array): The array to query
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (Array) The slice of array

---

### fill

```
fill(array, value, [start=0], [end=array.length])
```

**Purpose**: Fills elements of array with value from start up to, but not including, end.

**Parameters**:
- `array` (Array): The array to fill
- `value` (*): The value to fill array with
- `start` (number, optional): The start position. Default: 0
- `end` (number, optional): The end position. Default: array.length

**Returns**: (Array) The modified array

**Behavior**:
- **Mutates** the original array
- Negative indices are treated as offsets from end

---

### findIndex

```
findIndex(array, [predicate=_.identity], [fromIndex=0])
```

**Purpose**: Returns the index of the first element predicate returns truthy for.

**Parameters**:
- `array` (Array): The array to inspect
- `predicate` (Function|Object|Array|string): The function invoked per iteration
- `fromIndex` (number, optional): The index to search from. Default: 0

**Returns**: (number) The index of the found element, else -1

**Behavior**:
- Supports iteratee shorthand
- Returns -1 if no match found

---

### findLastIndex

```
findLastIndex(array, [predicate=_.identity], [fromIndex=array.length-1])
```

**Purpose**: Like `findIndex` except it iterates from right to left.

**Parameters**:
- `array` (Array): The array to inspect
- `predicate` (Function|Object|Array|string): The function invoked per iteration
- `fromIndex` (number, optional): The index to search from

**Returns**: (number) The index of the found element, else -1

---

### head / first

```
head(array)
```

**Purpose**: Gets the first element of array.

**Parameters**:
- `array` (Array): The array to query

**Returns**: (*) The first element of array

**Behavior**:
- Returns `undefined` for empty arrays
- Alias: `first`

---

### flatten

```
flatten(array)
```

**Purpose**: Flattens array a single level deep.

**Parameters**:
- `array` (Array): The array to flatten

**Returns**: (Array) The new flattened array

**Edge Cases**:
- `flatten([[1], [2, [3]]])` → `[1, 2, [3]]`
- `flatten([])` → `[]`

---

### flattenDeep

```
flattenDeep(array)
```

**Purpose**: Recursively flattens array to a single level.

**Parameters**:
- `array` (Array): The array to flatten

**Returns**: (Array) The new flattened array

---

### flattenDepth

```
flattenDepth(array, [depth=1])
```

**Purpose**: Recursively flattens array up to depth times.

**Parameters**:
- `array` (Array): The array to flatten
- `depth` (number, optional): The maximum recursion depth. Default: 1

**Returns**: (Array) The new flattened array

---

### fromPairs

```
fromPairs(pairs)
```

**Purpose**: Creates an object from an array of key-value pairs.

**Parameters**:
- `pairs` (Array): The key-value pairs

**Returns**: (Object) The new object

**Behavior**:
- Inverse of `toPairs`
- Later pairs overwrite earlier ones with same key

---

### indexOf

```
indexOf(array, value, [fromIndex=0])
```

**Purpose**: Gets the index at which the first occurrence of value is found.

**Parameters**:
- `array` (Array): The array to inspect
- `value` (*): The value to search for
- `fromIndex` (number, optional): The index to search from. Default: 0

**Returns**: (number) The index of the matched value, else -1

**Behavior**:
- Uses SameValueZero for equality
- Can find NaN (unlike native indexOf)

---

### initial

```
initial(array)
```

**Purpose**: Gets all but the last element of array.

**Parameters**:
- `array` (Array): The array to query

**Returns**: (Array) The slice of array

---

### intersection

```
intersection([arrays])
```

**Purpose**: Creates an array of unique values that are included in all given arrays.

**Parameters**:
- `arrays` (...Array): The arrays to inspect

**Returns**: (Array) The new array of intersecting values

**Behavior**:
- Uses SameValueZero for equality
- Result order is from the first array

---

### intersectionBy

```
intersectionBy([arrays], [iteratee=_.identity])
```

**Purpose**: Like `intersection` except it accepts an iteratee for comparison.

---

### intersectionWith

```
intersectionWith([arrays], [comparator])
```

**Purpose**: Like `intersection` except it accepts a comparator for custom equality.

---

### join

```
join(array, [separator=','])
```

**Purpose**: Converts all elements in array into a string separated by separator.

**Parameters**:
- `array` (Array): The array to convert
- `separator` (string, optional): The element separator. Default: ','

**Returns**: (string) The joined string

---

### last

```
last(array)
```

**Purpose**: Gets the last element of array.

**Parameters**:
- `array` (Array): The array to query

**Returns**: (*) The last element of array

---

### lastIndexOf

```
lastIndexOf(array, value, [fromIndex=array.length-1])
```

**Purpose**: Gets the index at which the last occurrence of value is found.

**Parameters**:
- `array` (Array): The array to inspect
- `value` (*): The value to search for
- `fromIndex` (number, optional): The index to search from

**Returns**: (number) The index of the matched value, else -1

---

### nth

```
nth(array, [n=0])
```

**Purpose**: Gets the element at index n of array.

**Parameters**:
- `array` (Array): The array to query
- `n` (number, optional): The index of the element to return. Default: 0

**Returns**: (*) The nth element of array

**Behavior**:
- Negative n counts from the end

---

### pull

```
pull(array, [values])
```

**Purpose**: Removes all given values from array using SameValueZero.

**Parameters**:
- `array` (Array): The array to modify
- `values` (...*): The values to remove

**Returns**: (Array) The modified array

**Behavior**:
- **Mutates** the original array
- Use `without` for non-mutating version

---

### pullAll

```
pullAll(array, values)
```

**Purpose**: Like `pull` except it accepts an array of values to remove.

**Parameters**:
- `array` (Array): The array to modify
- `values` (Array): The values to remove

**Returns**: (Array) The modified array

---

### pullAllBy

```
pullAllBy(array, values, [iteratee=_.identity])
```

**Purpose**: Like `pullAll` except it accepts an iteratee for comparison.

---

### pullAllWith

```
pullAllWith(array, values, [comparator])
```

**Purpose**: Like `pullAll` except it accepts a comparator for custom equality.

---

### pullAt

```
pullAt(array, [indexes])
```

**Purpose**: Removes elements from array at the given indexes and returns an array of removed elements.

**Parameters**:
- `array` (Array): The array to modify
- `indexes` (...(number|number[])): The indexes of elements to remove

**Returns**: (Array) The array of removed elements

**Behavior**:
- **Mutates** the original array
- Indexes can be specified individually or as arrays

---

### remove

```
remove(array, [predicate=_.identity])
```

**Purpose**: Removes all elements from array that predicate returns truthy for and returns an array of removed elements.

**Parameters**:
- `array` (Array): The array to modify
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (Array) The array of removed elements

**Behavior**:
- **Mutates** the original array
- Predicate receives (value, index, array)

---

### reverse

```
reverse(array)
```

**Purpose**: Reverses array so that the first element becomes the last, the second element becomes the second to last, and so on.

**Parameters**:
- `array` (Array): The array to modify

**Returns**: (Array) The modified array

**Behavior**:
- **Mutates** the original array

---

### slice

```
slice(array, [start=0], [end=array.length])
```

**Purpose**: Creates a slice of array from start up to, but not including, end.

**Parameters**:
- `array` (Array): The array to slice
- `start` (number, optional): The start position. Default: 0
- `end` (number, optional): The end position. Default: array.length

**Returns**: (Array) The slice of array

---

### sortedIndex

```
sortedIndex(array, value)
```

**Purpose**: Uses binary search to determine the lowest index at which value should be inserted into array to maintain sort order.

**Parameters**:
- `array` (Array): The sorted array to inspect
- `value` (*): The value to evaluate

**Returns**: (number) The index at which value should be inserted

**Behavior**:
- Assumes array is sorted in ascending order
- Uses comparison operator for numeric comparison

---

### sortedIndexBy

```
sortedIndexBy(array, value, [iteratee=_.identity])
```

**Purpose**: Like `sortedIndex` except it accepts an iteratee.

---

### sortedIndexOf

```
sortedIndexOf(array, value)
```

**Purpose**: Performs a binary search on a sorted array to find value.

**Parameters**:
- `array` (Array): The sorted array to inspect
- `value` (*): The value to search for

**Returns**: (number) The index of the matched value, else -1

---

### sortedLastIndex

```
sortedLastIndex(array, value)
```

**Purpose**: Like `sortedIndex` but returns the highest index at which value should be inserted.

---

### sortedLastIndexBy

```
sortedLastIndexBy(array, value, [iteratee=_.identity])
```

**Purpose**: Like `sortedLastIndex` except it accepts an iteratee.

---

### sortedLastIndexOf

```
sortedLastIndexOf(array, value)
```

**Purpose**: Like `sortedIndexOf` but returns the index of the last occurrence.

---

### sortedUniq

```
sortedUniq(array)
```

**Purpose**: Creates a duplicate-free version of a sorted array.

**Parameters**:
- `array` (Array): The sorted array to inspect

**Returns**: (Array) The new duplicate free array

**Behavior**:
- Optimized for sorted arrays (O(n) instead of O(n²))

---

### sortedUniqBy

```
sortedUniqBy(array, [iteratee])
```

**Purpose**: Like `sortedUniq` except it accepts an iteratee.

---

### tail

```
tail(array)
```

**Purpose**: Gets all but the first element of array.

**Parameters**:
- `array` (Array): The array to query

**Returns**: (Array) The slice of array

---

### take

```
take(array, [n=1])
```

**Purpose**: Creates a slice of array with n elements taken from the beginning.

**Parameters**:
- `array` (Array): The array to query
- `n` (number, optional): The number of elements to take. Default: 1

**Returns**: (Array) The slice of array

---

### takeRight

```
takeRight(array, [n=1])
```

**Purpose**: Creates a slice of array with n elements taken from the end.

---

### takeRightWhile

```
takeRightWhile(array, [predicate=_.identity])
```

**Purpose**: Creates a slice of array with elements taken from the end while predicate returns truthy.

---

### takeWhile

```
takeWhile(array, [predicate=_.identity])
```

**Purpose**: Creates a slice of array with elements taken from the beginning while predicate returns truthy.

---

### union

```
union([arrays])
```

**Purpose**: Creates an array of unique values, in order, from all given arrays.

**Parameters**:
- `arrays` (...Array): The arrays to inspect

**Returns**: (Array) The new array of combined values

**Behavior**:
- Uses SameValueZero for equality
- Result order is determined by the order values occur in the arrays

---

### unionBy

```
unionBy([arrays], [iteratee=_.identity])
```

**Purpose**: Like `union` except it accepts an iteratee.

---

### unionWith

```
unionWith([arrays], [comparator])
```

**Purpose**: Like `union` except it accepts a comparator.

---

### uniq

```
uniq(array)
```

**Purpose**: Creates a duplicate-free version of an array.

**Parameters**:
- `array` (Array): The array to inspect

**Returns**: (Array) The new duplicate free array

**Behavior**:
- Uses SameValueZero for equality
- First occurrence of each value is kept

---

### uniqBy

```
uniqBy(array, [iteratee=_.identity])
```

**Purpose**: Like `uniq` except it accepts an iteratee.

---

### uniqWith

```
uniqWith(array, [comparator])
```

**Purpose**: Like `uniq` except it accepts a comparator.

---

### unzip

```
unzip(array)
```

**Purpose**: Accepts an array of grouped elements and creates an array regrouping the elements to their pre-zip configuration.

**Parameters**:
- `array` (Array): The array of grouped elements to process

**Returns**: (Array) The new array of regrouped elements

**Behavior**:
- Inverse of `zip`

---

### unzipWith

```
unzipWith(array, [iteratee=_.identity])
```

**Purpose**: Like `unzip` except it accepts an iteratee to specify how regrouped values should be combined.

---

### without

```
without(array, [values])
```

**Purpose**: Creates an array excluding all given values.

**Parameters**:
- `array` (Array): The array to inspect
- `values` (...*): The values to exclude

**Returns**: (Array) The new array of filtered values

**Behavior**:
- Non-mutating version of `pull`
- Uses SameValueZero for equality

---

### xor

```
xor([arrays])
```

**Purpose**: Creates an array of unique values that is the symmetric difference of the given arrays.

**Parameters**:
- `arrays` (...Array): The arrays to inspect

**Returns**: (Array) The new array of filtered values

**Behavior**:
- Values appearing in an odd number of arrays are included

---

### xorBy

```
xorBy([arrays], [iteratee=_.identity])
```

**Purpose**: Like `xor` except it accepts an iteratee.

---

### xorWith

```
xorWith([arrays], [comparator])
```

**Purpose**: Like `xor` except it accepts a comparator.

---

### zip

```
zip([arrays])
```

**Purpose**: Creates an array of grouped elements, the first of which contains the first elements of the given arrays, the second of which contains the second elements, and so on.

**Parameters**:
- `arrays` (...Array): The arrays to process

**Returns**: (Array) The new array of grouped elements

---

### zipObject

```
zipObject([props=[]], [values=[]])
```

**Purpose**: Creates an object composed from arrays of keys and values.

**Parameters**:
- `props` (Array): The property identifiers
- `values` (Array): The property values

**Returns**: (Object) The new object

---

### zipObjectDeep

```
zipObjectDeep([props=[]], [values=[]])
```

**Purpose**: Like `zipObject` except it supports property paths.

---

### zipWith

```
zipWith([arrays], [iteratee=_.identity])
```

**Purpose**: Like `zip` except it accepts an iteratee to specify how grouped values should be combined.

---

## Collection Functions

### countBy

```
countBy(collection, [iteratee=_.identity])
```

**Purpose**: Creates an object composed of keys generated from the results of running each element of collection through iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function|string): The iteratee to transform keys

**Returns**: (Object) The composed aggregate object

**Behavior**:
- Values are counts of each group
- Supports iteratee shorthand

---

### forEach / each

```
forEach(collection, [iteratee=_.identity])
```

**Purpose**: Iterates over elements of collection and invokes iteratee for each element.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function): The function invoked per iteration

**Returns**: (*) The original collection

**Behavior**:
- Iteratee receives (value, index|key, collection)
- May exit early by returning `false` from iteratee
- Alias: `each`

---

### forEachRight / eachRight

```
forEachRight(collection, [iteratee=_.identity])
```

**Purpose**: Like `forEach` except it iterates from right to left.

---

### every

```
every(collection, [predicate=_.identity])
```

**Purpose**: Checks if predicate returns truthy for all elements of collection.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (boolean) `true` if all elements pass the predicate check, else `false`

**Behavior**:
- Stops iterating once predicate returns falsey
- Returns `true` for empty collections
- Supports iteratee shorthand

---

### filter

```
filter(collection, [predicate=_.identity])
```

**Purpose**: Iterates over elements of collection, returning an array of all elements predicate returns truthy for.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (Array) The new filtered array

---

### find

```
find(collection, [predicate=_.identity], [fromIndex=0])
```

**Purpose**: Iterates over elements of collection, returning the first element predicate returns truthy for.

**Parameters**:
- `collection` (Array|Object): The collection to inspect
- `predicate` (Function|Object|Array|string): The function invoked per iteration
- `fromIndex` (number, optional): The index to search from. Default: 0

**Returns**: (*) The matched element, else `undefined`

---

### findLast

```
findLast(collection, [predicate=_.identity], [fromIndex=collection.length-1])
```

**Purpose**: Like `find` except it iterates from right to left.

---

### flatMap

```
flatMap(collection, [iteratee=_.identity])
```

**Purpose**: Creates a flattened array of values by running each element in collection through iteratee and flattening the mapped results.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function|string): The function invoked per iteration

**Returns**: (Array) The new flattened array

**Behavior**:
- Equivalent to `flatten(map(collection, iteratee))`

---

### flatMapDeep

```
flatMapDeep(collection, [iteratee=_.identity])
```

**Purpose**: Like `flatMap` except it recursively flattens the mapped results.

---

### flatMapDepth

```
flatMapDepth(collection, [iteratee=_.identity], [depth=1])
```

**Purpose**: Like `flatMap` except it flattens up to depth times.

---

### groupBy

```
groupBy(collection, [iteratee=_.identity])
```

**Purpose**: Creates an object composed of keys generated from the results of running each element of collection through iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function|string): The iteratee to transform keys

**Returns**: (Object) The composed aggregate object

**Behavior**:
- Values are arrays of elements in each group
- Order of grouped values is determined by their order in collection

---

### includes

```
includes(collection, value, [fromIndex=0])
```

**Purpose**: Checks if value is in collection.

**Parameters**:
- `collection` (Array|Object|string): The collection to inspect
- `value` (*): The value to search for
- `fromIndex` (number, optional): The index to search from. Default: 0

**Returns**: (boolean) `true` if value is found, else `false`

**Behavior**:
- For strings, checks for substring
- Uses SameValueZero for equality

---

### invokeMap

```
invokeMap(collection, path, [args])
```

**Purpose**: Invokes the method at path of each element in collection, returning an array of the results.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `path` (Array|Function|string): The path of the method to invoke or the function invoked per iteration
- `args` (...*): The arguments to invoke each method with

**Returns**: (Array) The array of results

---

### keyBy

```
keyBy(collection, [iteratee=_.identity])
```

**Purpose**: Creates an object composed of keys generated from the results of running each element of collection through iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function|string): The iteratee to transform keys

**Returns**: (Object) The composed aggregate object

**Behavior**:
- Values are the last element responsible for generating the key

---

### map

```
map(collection, [iteratee=_.identity])
```

**Purpose**: Creates an array of values by running each element in collection through iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function|string): The function invoked per iteration

**Returns**: (Array) The new mapped array

**Behavior**:
- Iteratee receives (value, index|key, collection)
- Supports iteratee shorthand

---

### orderBy

```
orderBy(collection, [iteratees=[_.identity]], [orders])
```

**Purpose**: Creates an array of elements, sorted in specified order by the results of running each element through each iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratees` (Array[]|Function[]|Object[]|string[]): The iteratees to sort by
- `orders` (string[]): The sort orders ('asc' or 'desc')

**Returns**: (Array) The new sorted array

---

### partition

```
partition(collection, [predicate=_.identity])
```

**Purpose**: Creates an array of elements split into two groups, the first containing elements predicate returns truthy for, the second containing the rest.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (Array) The array of grouped elements

---

### reduce

```
reduce(collection, [iteratee=_.identity], [accumulator])
```

**Purpose**: Reduces collection to a value which is the accumulated result of running each element through iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratee` (Function): The function invoked per iteration
- `accumulator` (*): The initial value

**Returns**: (*) The accumulated value

**Behavior**:
- Iteratee receives (accumulator, value, index|key, collection)
- If accumulator not provided, first element is used

---

### reduceRight

```
reduceRight(collection, [iteratee=_.identity], [accumulator])
```

**Purpose**: Like `reduce` except it iterates from right to left.

---

### reject

```
reject(collection, [predicate=_.identity])
```

**Purpose**: The opposite of `filter`; returns elements predicate returns falsey for.

---

### sample

```
sample(collection)
```

**Purpose**: Gets a random element from collection.

**Parameters**:
- `collection` (Array|Object): The collection to sample

**Returns**: (*) The random element

---

### sampleSize

```
sampleSize(collection, [n=1])
```

**Purpose**: Gets n random elements at unique keys from collection up to the size of collection.

**Parameters**:
- `collection` (Array|Object): The collection to sample
- `n` (number, optional): The number of elements to sample. Default: 1

**Returns**: (Array) The random elements

---

### shuffle

```
shuffle(collection)
```

**Purpose**: Creates an array of shuffled values using a version of the Fisher-Yates shuffle.

**Parameters**:
- `collection` (Array|Object): The collection to shuffle

**Returns**: (Array) The new shuffled array

---

### size

```
size(collection)
```

**Purpose**: Gets the size of collection.

**Parameters**:
- `collection` (Array|Object|string): The collection to inspect

**Returns**: (number) The collection size

**Behavior**:
- Arrays and strings: length
- Objects: number of enumerable string keys
- null/undefined: 0

---

### some

```
some(collection, [predicate=_.identity])
```

**Purpose**: Checks if predicate returns truthy for any element of collection.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `predicate` (Function|Object|Array|string): The function invoked per iteration

**Returns**: (boolean) `true` if any element passes the predicate check, else `false`

---

### sortBy

```
sortBy(collection, [iteratees=[_.identity]])
```

**Purpose**: Creates an array of elements, sorted in ascending order by the results of running each element through each iteratee.

**Parameters**:
- `collection` (Array|Object): The collection to iterate over
- `iteratees` (...(Function|Function[]|Object|Object[]|string|string[])): The iteratees to sort by

**Returns**: (Array) The new sorted array

**Behavior**:
- Performs a stable sort
- Preserves original sort order of equal elements

---

## Date Functions

### now

```
now()
```

**Purpose**: Gets the timestamp of the number of milliseconds that have elapsed since the Unix epoch.

**Parameters**: None

**Returns**: (number) The timestamp

---

## Function Functions

### after

```
after(n, func)
```

**Purpose**: Creates a function that invokes func once it's called n or more times.

**Parameters**:
- `n` (number): The number of calls before func is invoked
- `func` (Function): The function to restrict

**Returns**: (Function) The new restricted function

---

### ary

```
ary(func, [n=func.length])
```

**Purpose**: Creates a function that invokes func, with up to n arguments, ignoring any additional arguments.

**Parameters**:
- `func` (Function): The function to cap arguments for
- `n` (number, optional): The arity cap. Default: func.length

**Returns**: (Function) The new capped function

---

### before

```
before(n, func)
```

**Purpose**: Creates a function that invokes func, with the this binding and arguments of the created function, while it's called less than n times.

**Parameters**:
- `n` (number): The number of calls at which func is no longer invoked
- `func` (Function): The function to restrict

**Returns**: (Function) The new restricted function

**Behavior**:
- Subsequent calls return result of last invocation

---

### bind

```
bind(func, thisArg, [partials])
```

**Purpose**: Creates a function that invokes func with the this binding of thisArg and partials prepended to the arguments it receives.

**Parameters**:
- `func` (Function): The function to bind
- `thisArg` (*): The this binding of func
- `partials` (...*): The arguments to be partially applied

**Returns**: (Function) The new bound function

**Behavior**:
- Supports placeholder for partial application

---

### bindKey

```
bindKey(object, key, [partials])
```

**Purpose**: Creates a function that invokes the method at object[key] with partials prepended to the arguments it receives.

**Parameters**:
- `object` (Object): The object to invoke the method on
- `key` (string): The key of the method
- `partials` (...*): The arguments to be partially applied

**Returns**: (Function) The new bound function

**Behavior**:
- Allows method to be replaced after binding

---

### curry

```
curry(func, [arity=func.length])
```

**Purpose**: Creates a function that accepts arguments of func and either invokes func returning its result, if at least arity number of arguments have been provided, or returns a function that accepts the remaining func arguments.

**Parameters**:
- `func` (Function): The function to curry
- `arity` (number, optional): The arity of func. Default: func.length

**Returns**: (Function) The new curried function

**Behavior**:
- Supports placeholder for partial application in any position

---

### curryRight

```
curryRight(func, [arity=func.length])
```

**Purpose**: Like `curry` except arguments are applied right to left.

---

### debounce

```
debounce(func, [wait=0], [options={}])
```

**Purpose**: Creates a debounced function that delays invoking func until after wait milliseconds have elapsed since the last time the debounced function was invoked.

**Parameters**:
- `func` (Function): The function to debounce
- `wait` (number, optional): The number of milliseconds to delay. Default: 0
- `options` (Object, optional): The options object

**Options**:
- `leading` (boolean): Invoke on leading edge. Default: false
- `maxWait` (number): Maximum time func can be delayed
- `trailing` (boolean): Invoke on trailing edge. Default: true

**Returns**: (Function) The new debounced function

**Methods on returned function**:
- `cancel()`: Cancels any pending invocations
- `flush()`: Immediately invokes any pending func calls

---

### defer

```
defer(func, [args])
```

**Purpose**: Defers invoking the func until the current call stack has cleared.

**Parameters**:
- `func` (Function): The function to defer
- `args` (...*): The arguments to invoke func with

**Returns**: (number) The timer id

---

### delay

```
delay(func, wait, [args])
```

**Purpose**: Invokes func after wait milliseconds.

**Parameters**:
- `func` (Function): The function to delay
- `wait` (number): The number of milliseconds to delay invocation
- `args` (...*): The arguments to invoke func with

**Returns**: (number) The timer id

---

### flip

```
flip(func)
```

**Purpose**: Creates a function that invokes func with arguments reversed.

**Parameters**:
- `func` (Function): The function to flip arguments for

**Returns**: (Function) The new flipped function

---

### memoize

```
memoize(func, [resolver])
```

**Purpose**: Creates a function that memoizes the result of func.

**Parameters**:
- `func` (Function): The function to have its output memoized
- `resolver` (Function, optional): The function to resolve the cache key

**Returns**: (Function) The new memoized function

**Behavior**:
- Cache is available as `cache` property on memoized function
- Default resolver uses first argument as cache key
- Cache type is configurable via `memoize.Cache`

---

### negate

```
negate(predicate)
```

**Purpose**: Creates a function that negates the result of the predicate func.

**Parameters**:
- `predicate` (Function): The predicate to negate

**Returns**: (Function) The new negated function

---

### once

```
once(func)
```

**Purpose**: Creates a function that is restricted to invoking func once.

**Parameters**:
- `func` (Function): The function to restrict

**Returns**: (Function) The new restricted function

**Behavior**:
- Repeat calls return result of first invocation

---

### overArgs

```
overArgs(func, [transforms=[_.identity]])
```

**Purpose**: Creates a function that invokes func with its arguments transformed.

**Parameters**:
- `func` (Function): The function to wrap
- `transforms` (...(Function|Function[])): The argument transforms

**Returns**: (Function) The new function

---

### partial

```
partial(func, [partials])
```

**Purpose**: Creates a function that invokes func with partials prepended to the arguments it receives.

**Parameters**:
- `func` (Function): The function to partially apply arguments to
- `partials` (...*): The arguments to be partially applied

**Returns**: (Function) The new partially applied function

**Behavior**:
- Supports placeholder for partial application

---

### partialRight

```
partialRight(func, [partials])
```

**Purpose**: Like `partial` except arguments are appended.

---

### rearg

```
rearg(func, indexes)
```

**Purpose**: Creates a function that invokes func with arguments arranged according to the specified indexes.

**Parameters**:
- `func` (Function): The function to rearrange arguments for
- `indexes` (...(number|number[])): The arranged argument indexes

**Returns**: (Function) The new function

---

### rest

```
rest(func, [start=func.length-1])
```

**Purpose**: Creates a function that invokes func with the this binding of the created function and arguments from start and beyond provided as an array.

**Parameters**:
- `func` (Function): The function to apply a rest parameter to
- `start` (number, optional): The start position of the rest parameter. Default: func.length-1

**Returns**: (Function) The new function

---

### spread

```
spread(func, [start=0])
```

**Purpose**: Creates a function that invokes func with the this binding of the created function and an array of arguments much like Function.prototype.apply.

**Parameters**:
- `func` (Function): The function to spread arguments over
- `start` (number, optional): The start position of the spread. Default: 0

**Returns**: (Function) The new function

---

### throttle

```
throttle(func, [wait=0], [options={}])
```

**Purpose**: Creates a throttled function that only invokes func at most once per every wait milliseconds.

**Parameters**:
- `func` (Function): The function to throttle
- `wait` (number, optional): The number of milliseconds to throttle invocations to. Default: 0
- `options` (Object, optional): The options object

**Options**:
- `leading` (boolean): Invoke on leading edge. Default: true
- `trailing` (boolean): Invoke on trailing edge. Default: true

**Returns**: (Function) The new throttled function

**Methods on returned function**:
- `cancel()`: Cancels any pending invocations
- `flush()`: Immediately invokes any pending func calls

---

### unary

```
unary(func)
```

**Purpose**: Creates a function that accepts up to one argument, ignoring any additional arguments.

**Parameters**:
- `func` (Function): The function to cap arguments for

**Returns**: (Function) The new capped function

---

### wrap

```
wrap(value, [wrapper=identity])
```

**Purpose**: Creates a function that provides value to wrapper as its first argument.

**Parameters**:
- `value` (*): The value to wrap
- `wrapper` (Function, optional): The wrapper function. Default: identity

**Returns**: (Function) The new function

---

## Lang Functions

### castArray

```
castArray(value)
```

**Purpose**: Casts value as an array if it's not one.

**Parameters**:
- `value` (*): The value to inspect

**Returns**: (Array) The cast array

**Behavior**:
- Returns value if already an array
- Returns `[value]` otherwise

---

### clone

```
clone(value)
```

**Purpose**: Creates a shallow clone of value.

**Parameters**:
- `value` (*): The value to clone

**Returns**: (*) The cloned value

**Behavior**:
- Clones arrays, objects, buffers, typed arrays, etc.
- Does not clone DOM elements
- Own enumerable string keyed properties are cloned

---

### cloneDeep

```
cloneDeep(value)
```

**Purpose**: Creates a deep clone of value.

**Parameters**:
- `value` (*): The value to recursively clone

**Returns**: (*) The deep cloned value

**Behavior**:
- Recursively clones nested objects and arrays
- Handles circular references

---

### cloneDeepWith

```
cloneDeepWith(value, [customizer])
```

**Purpose**: Like `cloneDeep` except it accepts customizer.

---

### cloneWith

```
cloneWith(value, [customizer])
```

**Purpose**: Like `clone` except it accepts customizer.

---

### conformsTo

```
conformsTo(object, source)
```

**Purpose**: Checks if object conforms to source by invoking the predicate properties of source with the corresponding property values of object.

**Parameters**:
- `object` (Object): The object to inspect
- `source` (Object): The object of property predicates to conform to

**Returns**: (boolean) `true` if object conforms, else `false`

---

### eq

```
eq(value, other)
```

**Purpose**: Performs a SameValueZero comparison between two values to determine if they are equivalent.

**Parameters**:
- `value` (*): The value to compare
- `other` (*): The other value to compare

**Returns**: (boolean) `true` if the values are equivalent, else `false`

---

### gt

```
gt(value, other)
```

**Purpose**: Checks if value is greater than other.

---

### gte

```
gte(value, other)
```

**Purpose**: Checks if value is greater than or equal to other.

---

### isArguments

```
isArguments(value)
```

**Purpose**: Checks if value is likely an arguments object.

---

### isArray

```
isArray(value)
```

**Purpose**: Checks if value is classified as an Array object.

---

### isArrayBuffer

```
isArrayBuffer(value)
```

**Purpose**: Checks if value is classified as an ArrayBuffer object.

---

### isArrayLike

```
isArrayLike(value)
```

**Purpose**: Checks if value is array-like.

**Behavior**:
- Value has a length property that is a non-negative integer not exceeding MAX_SAFE_INTEGER
- Not a function

---

### isArrayLikeObject

```
isArrayLikeObject(value)
```

**Purpose**: Like `isArrayLike` but also checks if value is an object.

---

### isBoolean

```
isBoolean(value)
```

**Purpose**: Checks if value is classified as a boolean primitive or object.

---

### isBuffer

```
isBuffer(value)
```

**Purpose**: Checks if value is a buffer.

---

### isDate

```
isDate(value)
```

**Purpose**: Checks if value is classified as a Date object.

---

### isElement

```
isElement(value)
```

**Purpose**: Checks if value is likely a DOM element.

---

### isEmpty

```
isEmpty(value)
```

**Purpose**: Checks if value is an empty object, collection, map, or set.

**Behavior**:
- Arrays/strings: length is 0
- Objects: no own enumerable string keyed properties
- Maps/Sets: size is 0
- Primitives (numbers, booleans): always true (considered empty)

---

### isEqual

```
isEqual(value, other)
```

**Purpose**: Performs a deep comparison between two values to determine if they are equivalent.

**Parameters**:
- `value` (*): The value to compare
- `other` (*): The other value to compare

**Returns**: (boolean) `true` if the values are equivalent, else `false`

**Behavior**:
- Compares arrays, buffers, objects, dates, errors, maps, numbers, regexps, sets, strings, symbols, typed arrays
- Handles circular references
- Own properties are compared; prototype chain and non-enumerable properties are not

---

### isEqualWith

```
isEqualWith(value, other, [customizer])
```

**Purpose**: Like `isEqual` except it accepts customizer.

---

### isError

```
isError(value)
```

**Purpose**: Checks if value is an Error, EvalError, RangeError, ReferenceError, SyntaxError, TypeError, or URIError object.

---

### isFinite

```
isFinite(value)
```

**Purpose**: Checks if value is a finite primitive number.

**Behavior**:
- Returns false for NaN, Infinity, -Infinity
- Returns false for non-number values (unlike native isFinite)

---

### isFunction

```
isFunction(value)
```

**Purpose**: Checks if value is classified as a Function object.

---

### isInteger

```
isInteger(value)
```

**Purpose**: Checks if value is an integer.

---

### isLength

```
isLength(value)
```

**Purpose**: Checks if value is a valid array-like length.

---

### isMap

```
isMap(value)
```

**Purpose**: Checks if value is classified as a Map object.

---

### isMatch

```
isMatch(object, source)
```

**Purpose**: Performs a partial deep comparison between object and source to determine if object contains equivalent property values.

**Parameters**:
- `object` (Object): The object to inspect
- `source` (Object): The object of property values to match

**Returns**: (boolean) `true` if object is a match, else `false`

---

### isMatchWith

```
isMatchWith(object, source, [customizer])
```

**Purpose**: Like `isMatch` except it accepts customizer.

---

### isNaN

```
isNaN(value)
```

**Purpose**: Checks if value is NaN.

**Behavior**:
- Only returns true for actual NaN (not undefined like native isNaN)

---

### isNative

```
isNative(value)
```

**Purpose**: Checks if value is a pristine native function.

---

### isNil

```
isNil(value)
```

**Purpose**: Checks if value is null or undefined.

---

### isNull

```
isNull(value)
```

**Purpose**: Checks if value is null.

---

### isNumber

```
isNumber(value)
```

**Purpose**: Checks if value is classified as a Number primitive or object.

---

### isObject

```
isObject(value)
```

**Purpose**: Checks if value is the language type of Object.

**Behavior**:
- Returns true for arrays, functions, objects, regexps, etc.
- Returns false for null

---

### isObjectLike

```
isObjectLike(value)
```

**Purpose**: Checks if value is object-like.

**Behavior**:
- Returns true if value is not null and has typeof 'object'

---

### isPlainObject

```
isPlainObject(value)
```

**Purpose**: Checks if value is a plain object created by Object constructor or object literal.

---

### isRegExp

```
isRegExp(value)
```

**Purpose**: Checks if value is classified as a RegExp object.

---

### isSafeInteger

```
isSafeInteger(value)
```

**Purpose**: Checks if value is a safe integer.

---

### isSet

```
isSet(value)
```

**Purpose**: Checks if value is classified as a Set object.

---

### isString

```
isString(value)
```

**Purpose**: Checks if value is classified as a String primitive or object.

---

### isSymbol

```
isSymbol(value)
```

**Purpose**: Checks if value is classified as a Symbol primitive or object.

---

### isTypedArray

```
isTypedArray(value)
```

**Purpose**: Checks if value is classified as a typed array.

---

### isUndefined

```
isUndefined(value)
```

**Purpose**: Checks if value is undefined.

---

### isWeakMap

```
isWeakMap(value)
```

**Purpose**: Checks if value is classified as a WeakMap object.

---

### isWeakSet

```
isWeakSet(value)
```

**Purpose**: Checks if value is classified as a WeakSet object.

---

### lt

```
lt(value, other)
```

**Purpose**: Checks if value is less than other.

---

### lte

```
lte(value, other)
```

**Purpose**: Checks if value is less than or equal to other.

---

### toArray

```
toArray(value)
```

**Purpose**: Converts value to an array.

**Behavior**:
- Strings: array of characters
- Map/Set: array of entries/values
- Objects: array of own enumerable string keyed property values
- null/undefined: empty array

---

### toFinite

```
toFinite(value)
```

**Purpose**: Converts value to a finite number.

---

### toInteger

```
toInteger(value)
```

**Purpose**: Converts value to an integer.

---

### toLength

```
toLength(value)
```

**Purpose**: Converts value to an integer suitable for use as the length of an array-like object.

---

### toNumber

```
toNumber(value)
```

**Purpose**: Converts value to a number.

---

### toPlainObject

```
toPlainObject(value)
```

**Purpose**: Converts value to a plain object flattening inherited enumerable string keyed properties.

---

### toSafeInteger

```
toSafeInteger(value)
```

**Purpose**: Converts value to a safe integer.

---

### toString

```
toString(value)
```

**Purpose**: Converts value to a string.

**Behavior**:
- null/undefined become empty string
- -0 is preserved as "-0"
- Arrays are joined with commas

---

## Math Functions

### add

```
add(augend, addend)
```

**Purpose**: Adds two numbers.

---

### ceil

```
ceil(number, [precision=0])
```

**Purpose**: Computes number rounded up to precision.

---

### divide

```
divide(dividend, divisor)
```

**Purpose**: Divide two numbers.

---

### floor

```
floor(number, [precision=0])
```

**Purpose**: Computes number rounded down to precision.

---

### max

```
max(array)
```

**Purpose**: Computes the maximum value of array.

**Returns**: undefined for empty arrays

---

### maxBy

```
maxBy(array, [iteratee=_.identity])
```

**Purpose**: Like `max` except it accepts iteratee.

---

### mean

```
mean(array)
```

**Purpose**: Computes the mean of the values in array.

---

### meanBy

```
meanBy(array, [iteratee=_.identity])
```

**Purpose**: Like `mean` except it accepts iteratee.

---

### min

```
min(array)
```

**Purpose**: Computes the minimum value of array.

---

### minBy

```
minBy(array, [iteratee=_.identity])
```

**Purpose**: Like `min` except it accepts iteratee.

---

### multiply

```
multiply(multiplier, multiplicand)
```

**Purpose**: Multiply two numbers.

---

### round

```
round(number, [precision=0])
```

**Purpose**: Computes number rounded to precision.

---

### subtract

```
subtract(minuend, subtrahend)
```

**Purpose**: Subtract two numbers.

---

### sum

```
sum(array)
```

**Purpose**: Computes the sum of the values in array.

---

### sumBy

```
sumBy(array, [iteratee=_.identity])
```

**Purpose**: Like `sum` except it accepts iteratee.

---

## Number Functions

### clamp

```
clamp(number, [lower], upper)
```

**Purpose**: Clamps number within the inclusive lower and upper bounds.

**Parameters**:
- `number` (number): The number to clamp
- `lower` (number, optional): The lower bound
- `upper` (number): The upper bound

**Returns**: (number) The clamped number

---

### inRange

```
inRange(number, [start=0], end)
```

**Purpose**: Checks if n is between start and up to, but not including, end.

**Parameters**:
- `number` (number): The number to check
- `start` (number, optional): The start of the range. Default: 0
- `end` (number): The end of the range

**Returns**: (boolean) `true` if number is in the range, else `false`

**Behavior**:
- If end is not specified, uses start as end and 0 as start
- If start > end, they are swapped

---

### random

```
random([lower=0], [upper=1], [floating])
```

**Purpose**: Produces a random number between the inclusive lower and upper bounds.

**Parameters**:
- `lower` (number, optional): The lower bound. Default: 0
- `upper` (number, optional): The upper bound. Default: 1
- `floating` (boolean, optional): Whether to return a floating-point number

**Returns**: (number) The random number

**Behavior**:
- If floating is undefined, returns integer unless either bound is floating-point

---

## Object Functions

### assign

```
assign(object, [sources])
```

**Purpose**: Assigns own enumerable string keyed properties of source objects to the destination object.

**Parameters**:
- `object` (Object): The destination object
- `sources` (...Object): The source objects

**Returns**: (Object) The destination object

**Behavior**:
- **Mutates** the destination object
- Later sources overwrite earlier ones

---

### assignIn / extend

```
assignIn(object, [sources])
```

**Purpose**: Like `assign` except it iterates over own and inherited source properties.

---

### assignInWith / extendWith

```
assignInWith(object, sources, [customizer])
```

**Purpose**: Like `assignIn` except it accepts customizer.

---

### assignWith

```
assignWith(object, sources, [customizer])
```

**Purpose**: Like `assign` except it accepts customizer.

---

### at

```
at(object, [paths])
```

**Purpose**: Creates an array of values corresponding to paths of object.

**Parameters**:
- `object` (Object): The object to iterate over
- `paths` (...(string|string[])): The property paths to pick

**Returns**: (Array) The picked values

---

### create

```
create(prototype, [properties])
```

**Purpose**: Creates an object that inherits from the prototype object.

**Parameters**:
- `prototype` (Object): The object to inherit from
- `properties` (Object, optional): The properties to assign to the object

**Returns**: (Object) The new object

---

### defaults

```
defaults(object, [sources])
```

**Purpose**: Assigns own and inherited enumerable string keyed properties of source objects to the destination object for all destination properties that resolve to undefined.

**Parameters**:
- `object` (Object): The destination object
- `sources` (...Object): The source objects

**Returns**: (Object) The destination object

**Behavior**:
- **Mutates** the destination object
- Does not overwrite existing defined values

---

### defaultsDeep

```
defaultsDeep(object, [sources])
```

**Purpose**: Like `defaults` except it recursively assigns default properties.

---

### entries / toPairs

```
toPairs(object)
```

**Purpose**: Creates an array of own enumerable string keyed-value pairs for object.

**Parameters**:
- `object` (Object): The object to query

**Returns**: (Array) The key-value pairs

---

### entriesIn / toPairsIn

```
toPairsIn(object)
```

**Purpose**: Creates an array of own and inherited enumerable string keyed-value pairs for object.

---

### findKey

```
findKey(object, [predicate=_.identity])
```

**Purpose**: Returns the key of the first element predicate returns truthy for.

---

### findLastKey

```
findLastKey(object, [predicate=_.identity])
```

**Purpose**: Like `findKey` except it iterates in reverse order.

---

### forIn

```
forIn(object, [iteratee=_.identity])
```

**Purpose**: Iterates over own and inherited enumerable string keyed properties of an object.

---

### forInRight

```
forInRight(object, [iteratee=_.identity])
```

**Purpose**: Like `forIn` except it iterates in reverse order.

---

### forOwn

```
forOwn(object, [iteratee=_.identity])
```

**Purpose**: Iterates over own enumerable string keyed properties of an object.

---

### forOwnRight

```
forOwnRight(object, [iteratee=_.identity])
```

**Purpose**: Like `forOwn` except it iterates in reverse order.

---

### functions

```
functions(object)
```

**Purpose**: Creates an array of function property names from own enumerable properties of object.

---

### functionsIn

```
functionsIn(object)
```

**Purpose**: Creates an array of function property names from own and inherited enumerable properties of object.

---

### get

```
get(object, path, [defaultValue])
```

**Purpose**: Gets the value at path of object.

**Parameters**:
- `object` (Object): The object to query
- `path` (Array|string): The path of the property to get
- `defaultValue` (*): The value returned for undefined resolved values

**Returns**: (*) The resolved value

**Behavior**:
- Returns defaultValue if resolved value is undefined
- Supports dot notation and bracket notation

---

### has

```
has(object, path)
```

**Purpose**: Checks if path is a direct property of object.

---

### hasIn

```
hasIn(object, path)
```

**Purpose**: Checks if path is a direct or inherited property of object.

---

### invert

```
invert(object)
```

**Purpose**: Creates an object composed of the inverted keys and values of object.

---

### invertBy

```
invertBy(object, [iteratee=_.identity])
```

**Purpose**: Like `invert` except it accepts iteratee and groups by resulting inverted value.

---

### invoke

```
invoke(object, path, [args])
```

**Purpose**: Invokes the method at path of object.

---

### keys

```
keys(object)
```

**Purpose**: Creates an array of the own enumerable string keyed property names of object.

---

### keysIn

```
keysIn(object)
```

**Purpose**: Creates an array of the own and inherited enumerable string keyed property names of object.

---

### mapKeys

```
mapKeys(object, [iteratee=_.identity])
```

**Purpose**: Creates an object with the same values as object and keys generated by running each own enumerable string keyed property of object through iteratee.

---

### mapValues

```
mapValues(object, [iteratee=_.identity])
```

**Purpose**: Creates an object with the same keys as object and values generated by running each own enumerable string keyed property of object through iteratee.

---

### merge

```
merge(object, [sources])
```

**Purpose**: Recursively merges own and inherited enumerable string keyed properties of source objects into the destination object.

**Behavior**:
- **Mutates** the destination object
- Arrays are concatenated, objects are merged recursively

---

### mergeWith

```
mergeWith(object, sources, customizer)
```

**Purpose**: Like `merge` except it accepts customizer.

---

### omit

```
omit(object, [paths])
```

**Purpose**: Creates an object composed of the own and inherited enumerable property paths of object that are not omitted.

**Parameters**:
- `object` (Object): The source object
- `paths` (...(string|string[])): The property paths to omit

**Returns**: (Object) The new object

---

### omitBy

```
omitBy(object, [predicate=_.identity])
```

**Purpose**: Creates an object composed of the own and inherited enumerable string keyed properties of object that predicate doesn't return truthy for.

---

### pick

```
pick(object, [paths])
```

**Purpose**: Creates an object composed of the picked object properties.

---

### pickBy

```
pickBy(object, [predicate=_.identity])
```

**Purpose**: Creates an object composed of the object properties predicate returns truthy for.

---

### result

```
result(object, path, [defaultValue])
```

**Purpose**: Like `get` except if the resolved value is a function it's invoked with the this binding of its parent object.

---

### set

```
set(object, path, value)
```

**Purpose**: Sets the value at path of object.

**Parameters**:
- `object` (Object): The object to modify
- `path` (Array|string): The path of the property to set
- `value` (*): The value to set

**Returns**: (Object) The modified object

**Behavior**:
- **Mutates** the object
- Creates path if it doesn't exist (arrays for numeric indexes, objects otherwise)

---

### setWith

```
setWith(object, path, value, [customizer])
```

**Purpose**: Like `set` except it accepts customizer.

---

### transform

```
transform(object, [iteratee=_.identity], [accumulator])
```

**Purpose**: Iterates over own enumerable string keyed properties of an object and invokes iteratee for each property.

---

### unset

```
unset(object, path)
```

**Purpose**: Removes the property at path of object.

**Behavior**:
- **Mutates** the object
- Returns true if deleted, false otherwise

---

### update

```
update(object, path, updater)
```

**Purpose**: Like `set` except accepts updater to produce the value to set.

---

### updateWith

```
updateWith(object, path, updater, [customizer])
```

**Purpose**: Like `update` except it accepts customizer.

---

### values

```
values(object)
```

**Purpose**: Creates an array of the own enumerable string keyed property values of object.

---

### valuesIn

```
valuesIn(object)
```

**Purpose**: Creates an array of the own and inherited enumerable string keyed property values of object.

---

## Seq Functions

### chain

```
chain(value)
```

**Purpose**: Creates a wrapper instance with explicit method chain sequences enabled.

**Parameters**:
- `value` (*): The value to wrap

**Returns**: (Object) The new wrapper instance

---

### tap

```
tap(value, interceptor)
```

**Purpose**: Invokes interceptor and returns value.

**Parameters**:
- `value` (*): The value to provide to interceptor
- `interceptor` (Function): The function to invoke

**Returns**: (*) The original value

**Behavior**:
- Used to "tap into" a method chain for side effects

---

### thru

```
thru(value, interceptor)
```

**Purpose**: Invokes interceptor with value and returns the result of interceptor.

**Parameters**:
- `value` (*): The value to provide to interceptor
- `interceptor` (Function): The function to invoke

**Returns**: (*) The result of interceptor

---

## String Functions

### camelCase

```
camelCase([string=''])
```

**Purpose**: Converts string to camel case.

---

### capitalize

```
capitalize([string=''])
```

**Purpose**: Converts the first character of string to upper case and the remaining to lower case.

---

### deburr

```
deburr([string=''])
```

**Purpose**: Deburrs string by converting Latin-1 Supplement and Latin Extended-A letters to basic Latin letters and removing combining diacritical marks.

---

### endsWith

```
endsWith([string=''], [target], [position=string.length])
```

**Purpose**: Checks if string ends with the given target string.

---

### escape

```
escape([string=''])
```

**Purpose**: Converts the characters "&", "<", ">", '"', and "'" in string to their corresponding HTML entities.

---

### escapeRegExp

```
escapeRegExp([string=''])
```

**Purpose**: Escapes the RegExp special characters in string.

---

### kebabCase

```
kebabCase([string=''])
```

**Purpose**: Converts string to kebab case.

---

### lowerCase

```
lowerCase([string=''])
```

**Purpose**: Converts string, as space separated words, to lower case.

---

### lowerFirst

```
lowerFirst([string=''])
```

**Purpose**: Converts the first character of string to lower case.

---

### pad

```
pad([string=''], [length=0], [chars=' '])
```

**Purpose**: Pads string on the left and right sides if it's shorter than length.

---

### padEnd

```
padEnd([string=''], [length=0], [chars=' '])
```

**Purpose**: Pads string on the right side if it's shorter than length.

---

### padStart

```
padStart([string=''], [length=0], [chars=' '])
```

**Purpose**: Pads string on the left side if it's shorter than length.

---

### parseInt

```
parseInt(string, [radix=10])
```

**Purpose**: Converts string to an integer of the specified radix.

---

### repeat

```
repeat([string=''], [n=1])
```

**Purpose**: Repeats the given string n times.

---

### replace

```
replace([string=''], pattern, replacement)
```

**Purpose**: Replaces matches for pattern in string with replacement.

---

### snakeCase

```
snakeCase([string=''])
```

**Purpose**: Converts string to snake case.

---

### split

```
split([string=''], separator, [limit])
```

**Purpose**: Splits string by separator.

---

### startCase

```
startCase([string=''])
```

**Purpose**: Converts string to start case.

---

### startsWith

```
startsWith([string=''], [target], [position=0])
```

**Purpose**: Checks if string starts with the given target string.

---

### template

```
template([string=''], [options={}])
```

**Purpose**: Creates a compiled template function that can interpolate data properties.

**Parameters**:
- `string` (string): The template string
- `options` (Object): The options object

**Options**:
- `escape` (RegExp): The "escape" delimiter regexp
- `evaluate` (RegExp): The "evaluate" delimiter regexp
- `interpolate` (RegExp): The "interpolate" delimiter regexp
- `sourceURL` (string): The sourceURL of the compiled template
- `variable` (string): The data object variable name
- `imports` (Object): Object to import into the template as free variables

**Returns**: (Function) The compiled template function

---

### toLower

```
toLower([string=''])
```

**Purpose**: Converts string, as a whole, to lower case.

---

### toUpper

```
toUpper([string=''])
```

**Purpose**: Converts string, as a whole, to upper case.

---

### trim

```
trim([string=''], [chars=whitespace])
```

**Purpose**: Removes leading and trailing whitespace or specified characters from string.

---

### trimEnd

```
trimEnd([string=''], [chars=whitespace])
```

**Purpose**: Removes trailing whitespace or specified characters from string.

---

### trimStart

```
trimStart([string=''], [chars=whitespace])
```

**Purpose**: Removes leading whitespace or specified characters from string.

---

### truncate

```
truncate([string=''], [options={}])
```

**Purpose**: Truncates string if it's longer than the given maximum string length.

**Options**:
- `length` (number): Maximum string length. Default: 30
- `omission` (string): The string to indicate omission. Default: '...'
- `separator` (RegExp|string): The separator pattern to truncate to

---

### unescape

```
unescape([string=''])
```

**Purpose**: The inverse of `escape`; converts HTML entities to their corresponding characters.

---

### upperCase

```
upperCase([string=''])
```

**Purpose**: Converts string, as space separated words, to upper case.

---

### upperFirst

```
upperFirst([string=''])
```

**Purpose**: Converts the first character of string to upper case.

---

### words

```
words([string=''], [pattern])
```

**Purpose**: Splits string into an array of its words.

**Parameters**:
- `string` (string): The string to inspect
- `pattern` (RegExp|string): The pattern to match words

**Returns**: (Array) The words of string

---

## Util Functions

### attempt

```
attempt(func, [args])
```

**Purpose**: Attempts to invoke func, returning either the result or the caught error object.

---

### bindAll

```
bindAll(object, methodNames)
```

**Purpose**: Binds methods of an object to the object itself, overwriting the existing method.

---

### cond

```
cond(pairs)
```

**Purpose**: Creates a function that iterates over pairs and invokes the corresponding function of the first predicate to return truthy.

---

### conforms

```
conforms(source)
```

**Purpose**: Creates a function that invokes the predicate properties of source with the corresponding property values of a given object, returning true if all predicates return truthy, else false.

---

### constant

```
constant(value)
```

**Purpose**: Creates a function that returns value.

---

### defaultTo

```
defaultTo(value, defaultValue)
```

**Purpose**: Checks value to determine whether a default value should be returned in its place.

**Behavior**:
- Returns defaultValue if value is NaN, null, or undefined

---

### flow

```
flow([funcs])
```

**Purpose**: Creates a function that returns the result of invoking the given functions in left-to-right order.

---

### flowRight

```
flowRight([funcs])
```

**Purpose**: Like `flow` except it invokes functions right-to-left.

---

### identity

```
identity(value)
```

**Purpose**: Returns the first argument it receives.

---

### iteratee

```
iteratee([func=_.identity])
```

**Purpose**: Creates a function that invokes func with the arguments of the created function.

**Behavior**:
- Handles iteratee shorthand (property, matches, matchesProperty)

---

### matches

```
matches(source)
```

**Purpose**: Creates a function that performs a partial deep comparison between a given object and source, returning true if the given object has equivalent property values.

---

### matchesProperty

```
matchesProperty(path, srcValue)
```

**Purpose**: Creates a function that performs a partial deep comparison between the value at path of a given object to srcValue.

---

### method

```
method(path, [args])
```

**Purpose**: Creates a function that invokes the method at path of a given object.

---

### methodOf

```
methodOf(object, [args])
```

**Purpose**: The opposite of `method`; creates a function that invokes the method at a given path of object.

---

### mixin

```
mixin([object=lodash], source, [options])
```

**Purpose**: Adds all own enumerable string keyed function properties of a source object to the destination object.

---

### noConflict

```
noConflict()
```

**Purpose**: Reverts the _ variable to its previous value and returns a reference to the lodash function.

---

### noop

```
noop()
```

**Purpose**: Returns undefined regardless of the arguments provided.

---

### nthArg

```
nthArg([n=0])
```

**Purpose**: Creates a function that gets the argument at index n.

---

### over

```
over([iteratees=[_.identity]])
```

**Purpose**: Creates a function that invokes iteratees with the arguments it receives and returns their results.

---

### overEvery

```
overEvery([predicates=[_.identity]])
```

**Purpose**: Creates a function that checks if all of the predicates return truthy when invoked with the arguments it receives.

---

### overSome

```
overSome([predicates=[_.identity]])
```

**Purpose**: Creates a function that checks if any of the predicates return truthy when invoked with the arguments it receives.

---

### property

```
property(path)
```

**Purpose**: Creates a function that returns the value at path of a given object.

---

### propertyOf

```
propertyOf(object)
```

**Purpose**: The opposite of `property`; creates a function that returns the value at a given path of object.

---

### range

```
range([start=0], end, [step=1])
```

**Purpose**: Creates an array of numbers progressing from start up to, but not including, end.

---

### rangeRight

```
rangeRight([start=0], end, [step=1])
```

**Purpose**: Like `range` except it populates values in descending order.

---

### runInContext

```
runInContext([context=root])
```

**Purpose**: Create a new pristine lodash function using the context object.

---

### stubArray

```
stubArray()
```

**Purpose**: Returns a new empty array.

---

### stubFalse

```
stubFalse()
```

**Purpose**: Returns false.

---

### stubObject

```
stubObject()
```

**Purpose**: Returns a new empty object.

---

### stubString

```
stubString()
```

**Purpose**: Returns an empty string.

---

### stubTrue

```
stubTrue()
```

**Purpose**: Returns true.

---

### times

```
times(n, [iteratee=_.identity])
```

**Purpose**: Invokes the iteratee n times, returning an array of the results.

---

### toPath

```
toPath(value)
```

**Purpose**: Converts value to a property path array.

---

### uniqueId

```
uniqueId([prefix=''])
```

**Purpose**: Generates a unique ID.

**Parameters**:
- `prefix` (string, optional): The value to prefix the ID with

**Returns**: (string) The unique ID

**Behavior**:
- IDs are unique within the current runtime
- Counter increments with each call

---

## Properties

### VERSION

```
_.VERSION
```

**Type**: (string)

The semantic version number.

---

### templateSettings

```
_.templateSettings
```

**Type**: (Object)

Default settings for `_.template`.

**Properties**:
- `escape` (RegExp): The "escape" delimiter regexp
- `evaluate` (RegExp): The "evaluate" delimiter regexp
- `interpolate` (RegExp): The "interpolate" delimiter regexp
- `variable` (string): The data object variable name
- `imports` (Object): Object to import into the template as free variables

---

## Chaining Methods

When using `_(value)` or `_.chain(value)`, the following methods are available on the wrapper:

### Wrapper Methods That Return Wrapped Values

Methods that transform collections return wrapped values (allowing continued chaining):
- `at`, `compact`, `concat`, `difference`, `differenceBy`, `differenceWith`, `drop`, `dropRight`, `dropRightWhile`, `dropWhile`, `fill`, `filter`, `flatMap`, `flatMapDeep`, `flatMapDepth`, `flatten`, `flattenDeep`, `flattenDepth`, `fromPairs`, `initial`, `intersection`, `intersectionBy`, `intersectionWith`, `invokeMap`, `keys`, `keysIn`, `map`, `omit`, `omitBy`, `orderBy`, `pick`, `pickBy`, `pull`, `pullAll`, `pullAllBy`, `pullAllWith`, `pullAt`, `reject`, `remove`, `rest`, `reverse`, `shuffle`, `slice`, `sortBy`, `take`, `takeRight`, `takeRightWhile`, `takeWhile`, `toPairs`, `toPairsIn`, `transform`, `union`, `unionBy`, `unionWith`, `uniq`, `uniqBy`, `uniqWith`, `unset`, `unzip`, `unzipWith`, `values`, `valuesIn`, `without`, `xor`, `xorBy`, `xorWith`, `zip`, `zipObject`, `zipObjectDeep`, `zipWith`

### Wrapper Methods That Return Unwrapped Values

Methods that return primitive or non-collection values return unwrapped values:
- `add`, `at`, `ceil`, `countBy`, `divide`, `every`, `find`, `findIndex`, `findKey`, `findLast`, `findLastIndex`, `findLastKey`, `first`, `floor`, `groupBy`, `head`, `includes`, `indexOf`, `inRange`, `join`, `keyBy`, `last`, `lastIndexOf`, `max`, `maxBy`, `mean`, `meanBy`, `min`, `minBy`, `multiply`, `nth`, `partition`, `random`, `reduce`, `reduceRight`, `round`, `sample`, `sampleSize`, `size`, `some`, `sortedIndex`, `sortedIndexBy`, `sortedIndexOf`, `sortedLastIndex`, `sortedLastIndexBy`, `sortedLastIndexOf`, `subtract`, `sum`, `sumBy`, `toNumber`

### Wrapper-Specific Methods

- `chain()` - Enables explicit chaining
- `commit()` - Executes the chain sequence and returns wrapped result
- `next()` - Returns next value in sequence (iterator protocol)
- `plant(value)` - Creates a clone of the chain with value as the wrapped value
- `reverse()` - Reverses the wrapper
- `toJSON()` / `valueOf()` / `value()` - Extracts the unwrapped value

---

## Aliases

| Alias | Original |
|-------|----------|
| `each` | `forEach` |
| `eachRight` | `forEachRight` |
| `entries` | `toPairs` |
| `entriesIn` | `toPairsIn` |
| `extend` | `assignIn` |
| `extendWith` | `assignInWith` |
| `first` | `head` |

---

## Iteratee Shorthand

Many methods accept iteratee shorthand:

### Property Shorthand (String)

```
_.map(users, 'name')
// equivalent to: _.map(users, u => u.name)
```

### Property Path Shorthand (String)

```
_.map(users, 'address.city')
// equivalent to: _.map(users, u => u.address.city)
```

### Matches Shorthand (Object)

```
_.filter(users, { active: true })
// equivalent to: _.filter(users, u => u.active === true)
```

### MatchesProperty Shorthand (Array)

```
_.filter(users, ['active', true])
// equivalent to: _.filter(users, u => u.active === true)
```
