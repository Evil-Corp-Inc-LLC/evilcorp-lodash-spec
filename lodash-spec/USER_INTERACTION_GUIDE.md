# User Interaction Guide

This document provides usage patterns and examples for the utility library. All examples demonstrate the expected behavior from the specification.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Array Operations](#2-array-operations)
3. [Collection Operations](#3-collection-operations)
4. [Object Operations](#4-object-operations)
5. [String Operations](#5-string-operations)
6. [Function Utilities](#6-function-utilities)
7. [Value Wrapping and Chaining](#7-value-wrapping-and-chaining)
8. [Template System](#8-template-system)
9. [Functional Programming Variant](#9-functional-programming-variant)
10. [Library Extension](#10-library-extension)
11. [Module Loading Patterns](#11-module-loading-patterns)
12. [Common Patterns](#12-common-patterns)
13. [Best Practices](#13-best-practices)

---

## 1. Getting Started

### 1.1 Basic Import

```javascript
// CommonJS
var _ = require('utilitylib');

// ES Modules
import _ from 'utilitylib';

// Browser (script tag)
// <script src="utilitylib.js"></script>
// _ is available globally
```

### 1.2 First Function Call

```javascript
// Simple array operation
var numbers = [1, 2, 3, 4, 5];
var doubled = _.map(numbers, function(n) { return n * 2; });
// doubled is [2, 4, 6, 8, 10]
```

### 1.3 Checking Version

```javascript
console.log(_.VERSION);
// Outputs version string like "1.0.0"
```

---

## 2. Array Operations

### 2.1 Transforming Arrays

```javascript
// Splitting into chunks
var items = [1, 2, 3, 4, 5, 6, 7];
_.chunk(items, 3);
// [[1, 2, 3], [4, 5, 6], [7]]

// Flattening nested arrays
var nested = [[1, 2], [3, [4, 5]]];
_.flatten(nested);
// [1, 2, 3, [4, 5]]

_.flattenDeep(nested);
// [1, 2, 3, 4, 5]

// Removing falsey values
var mixed = [0, 1, false, 2, '', 3, null, undefined, NaN];
_.compact(mixed);
// [1, 2, 3]
```

### 2.2 Set Operations

```javascript
var arr1 = [1, 2, 3, 4];
var arr2 = [3, 4, 5, 6];

// Union (combined unique values)
_.union(arr1, arr2);
// [1, 2, 3, 4, 5, 6]

// Intersection (common values)
_.intersection(arr1, arr2);
// [3, 4]

// Difference (values in first not in second)
_.difference(arr1, arr2);
// [1, 2]

// Symmetric difference (values in either but not both)
_.xor(arr1, arr2);
// [1, 2, 5, 6]
```

### 2.3 Removing Duplicates

```javascript
// Simple unique
var dupes = [1, 2, 1, 3, 2, 4];
_.uniq(dupes);
// [1, 2, 3, 4]

// Unique by property
var users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 1, name: 'Alice' }
];
_.uniqBy(users, 'id');
// [{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }]
```

### 2.4 Slicing and Dicing

```javascript
var arr = [1, 2, 3, 4, 5];

// First and last elements
_.head(arr);  // 1
_.last(arr);  // 5

// All but first/last
_.tail(arr);     // [2, 3, 4, 5]
_.initial(arr);  // [1, 2, 3, 4]

// Take and drop
_.take(arr, 3);      // [1, 2, 3]
_.takeRight(arr, 2); // [4, 5]
_.drop(arr, 2);      // [3, 4, 5]
_.dropRight(arr, 1); // [1, 2, 3, 4]
```

### 2.5 Finding Elements

```javascript
var numbers = [10, 20, 30, 40, 50];

// Find by predicate
_.find(numbers, function(n) { return n > 25; });
// 30

// Find index
_.findIndex(numbers, function(n) { return n > 25; });
// 2

// Using sorted arrays (binary search)
_.sortedIndex([10, 20, 30, 40], 25);
// 2 (index where 25 should be inserted)
```

---

## 3. Collection Operations

### 3.1 Iterating

```javascript
var collection = [1, 2, 3];

// forEach
_.forEach(collection, function(value, index) {
  console.log(index + ': ' + value);
});
// 0: 1
// 1: 2
// 2: 3

// Early exit with return false
_.forEach(collection, function(value) {
  if (value === 2) return false;
  console.log(value);
});
// 1 (stops at 2)
```

### 3.2 Transforming

```javascript
var users = [
  { name: 'Alice', age: 25 },
  { name: 'Bob', age: 30 },
  { name: 'Carol', age: 35 }
];

// Map to extract property
_.map(users, 'name');
// ['Alice', 'Bob', 'Carol']

// Map with function
_.map(users, function(u) { return u.name.toUpperCase(); });
// ['ALICE', 'BOB', 'CAROL']
```

### 3.3 Filtering

```javascript
var products = [
  { name: 'Apple', price: 1.5, inStock: true },
  { name: 'Banana', price: 0.75, inStock: false },
  { name: 'Cherry', price: 3.0, inStock: true }
];

// Filter by object match
_.filter(products, { inStock: true });
// [{ name: 'Apple', ... }, { name: 'Cherry', ... }]

// Filter by predicate
_.filter(products, function(p) { return p.price > 1; });
// [{ name: 'Apple', ... }, { name: 'Cherry', ... }]

// Reject (opposite of filter)
_.reject(products, { inStock: true });
// [{ name: 'Banana', ... }]
```

### 3.4 Aggregating

```javascript
var numbers = [1, 2, 3, 4, 5];

// Reduce
_.reduce(numbers, function(sum, n) { return sum + n; }, 0);
// 15

// Check all/any
_.every(numbers, function(n) { return n > 0; });
// true

_.some(numbers, function(n) { return n > 4; });
// true
```

### 3.5 Grouping

```javascript
var items = [
  { type: 'fruit', name: 'apple' },
  { type: 'veggie', name: 'carrot' },
  { type: 'fruit', name: 'banana' }
];

// Group by property
_.groupBy(items, 'type');
// {
//   fruit: [{ type: 'fruit', name: 'apple' }, { type: 'fruit', name: 'banana' }],
//   veggie: [{ type: 'veggie', name: 'carrot' }]
// }

// Count by property
_.countBy(items, 'type');
// { fruit: 2, veggie: 1 }
```

### 3.6 Sorting

```javascript
var users = [
  { name: 'Bob', age: 30 },
  { name: 'Alice', age: 25 },
  { name: 'Carol', age: 35 }
];

// Sort by single property
_.sortBy(users, 'age');
// [{ name: 'Alice', age: 25 }, { name: 'Bob', age: 30 }, { name: 'Carol', age: 35 }]

// Sort with custom order
_.orderBy(users, ['age'], ['desc']);
// [{ name: 'Carol', age: 35 }, { name: 'Bob', age: 30 }, { name: 'Alice', age: 25 }]
```

---

## 4. Object Operations

### 4.1 Property Access

```javascript
var user = {
  name: 'Alice',
  address: {
    city: 'Wonderland',
    zip: '12345'
  }
};

// Get nested property
_.get(user, 'address.city');
// 'Wonderland'

_.get(user, 'address.country', 'Unknown');
// 'Unknown' (default value)

// Set nested property
_.set(user, 'address.country', 'Fantasy');
// user.address.country is now 'Fantasy'

// Check property existence
_.has(user, 'address.city');
// true
```

### 4.2 Object Manipulation

```javascript
var obj1 = { a: 1, b: 2 };
var obj2 = { b: 3, c: 4 };

// Merge (mutates first object)
_.merge(obj1, obj2);
// obj1 is now { a: 1, b: 3, c: 4 }

// Assign (shallow, mutates)
var target = { a: 1 };
_.assign(target, { b: 2 }, { c: 3 });
// target is { a: 1, b: 2, c: 3 }

// Defaults (does not overwrite)
var config = { port: 3000 };
_.defaults(config, { port: 8080, host: 'localhost' });
// config is { port: 3000, host: 'localhost' }
```

### 4.3 Picking and Omitting

```javascript
var user = { id: 1, name: 'Alice', password: 'secret', email: 'alice@example.com' };

// Pick specific properties
_.pick(user, ['name', 'email']);
// { name: 'Alice', email: 'alice@example.com' }

// Omit specific properties
_.omit(user, ['password']);
// { id: 1, name: 'Alice', email: 'alice@example.com' }

// Pick by predicate
_.pickBy(user, function(value) { return typeof value === 'string'; });
// { name: 'Alice', password: 'secret', email: 'alice@example.com' }
```

### 4.4 Keys and Values

```javascript
var obj = { a: 1, b: 2, c: 3 };

_.keys(obj);
// ['a', 'b', 'c']

_.values(obj);
// [1, 2, 3]

_.toPairs(obj);
// [['a', 1], ['b', 2], ['c', 3]]

_.invert(obj);
// { '1': 'a', '2': 'b', '3': 'c' }
```

### 4.5 Deep Cloning

```javascript
var original = {
  name: 'Alice',
  scores: [90, 85, 88],
  metadata: { created: new Date() }
};

// Shallow clone
var shallow = _.clone(original);
shallow.scores.push(95);
// original.scores is also [90, 85, 88, 95] (shared reference)

// Deep clone
var deep = _.cloneDeep(original);
deep.scores.push(95);
// original.scores is still [90, 85, 88]
```

---

## 5. String Operations

### 5.1 Case Conversion

```javascript
// Different case formats
_.camelCase('hello world');
// 'helloWorld'

_.kebabCase('Hello World');
// 'hello-world'

_.snakeCase('Hello World');
// 'hello_world'

_.startCase('helloWorld');
// 'Hello World'

// Capitalize first letter
_.capitalize('hello');
// 'Hello'

_.upperFirst('hello');
// 'Hello'

_.lowerFirst('HELLO');
// 'hELLO'
```

### 5.2 String Manipulation

```javascript
// Trimming
_.trim('  hello  ');
// 'hello'

_.trim('---hello---', '-');
// 'hello'

// Padding
_.pad('hello', 10);
// '  hello   '

_.padStart('5', 3, '0');
// '005'

_.padEnd('hello', 8, '.');
// 'hello...'

// Repeating
_.repeat('ab', 3);
// 'ababab'

// Truncating
_.truncate('This is a long string', { length: 15 });
// 'This is a lo...'
```

### 5.3 HTML Escaping

```javascript
// Escape HTML entities
_.escape('<div>Hello & "World"</div>');
// '&lt;div&gt;Hello &amp; &quot;World&quot;&lt;/div&gt;'

// Unescape
_.unescape('&lt;div&gt;');
// '<div>'
```

### 5.4 Word Operations

```javascript
// Split into words
_.words('fred, barney, & pebbles');
// ['fred', 'barney', 'pebbles']

// Remove diacritics
_.deburr('déjà vu');
// 'deja vu'
```

---

## 6. Function Utilities

### 6.1 Debounce and Throttle

```javascript
// Debounce - wait until calls stop
var search = _.debounce(function(query) {
  console.log('Searching for: ' + query);
}, 300);

// Called rapidly, only executes once after 300ms of no calls
search('h');
search('he');
search('hel');
search('help');
// Only logs: "Searching for: help"

// Throttle - execute at most once per interval
var log = _.throttle(function() {
  console.log('Logged');
}, 1000);

// Called rapidly, executes at most once per second
```

### 6.2 Memoization

```javascript
var fibonacci = _.memoize(function(n) {
  return n < 2 ? n : fibonacci(n - 1) + fibonacci(n - 2);
});

fibonacci(40);
// Fast due to caching

// Access cache
console.log(fibonacci.cache);

// Clear cache
fibonacci.cache.clear();
```

### 6.3 Currying

```javascript
// Create curried function
var add = _.curry(function(a, b, c) {
  return a + b + c;
});

add(1)(2)(3);
// 6

add(1, 2)(3);
// 6

add(1)(2, 3);
// 6

// Partial application with placeholder
var addOne = add(1, _, _);
addOne(2)(3);
// 6
```

### 6.4 Function Control

```javascript
// Execute only once
var initialize = _.once(function() {
  console.log('Initialized');
  return { ready: true };
});

initialize();  // Logs "Initialized", returns { ready: true }
initialize();  // Returns { ready: true } without logging

// Execute after N calls
var afterThree = _.after(3, function() {
  console.log('Called!');
});

afterThree();  // nothing
afterThree();  // nothing
afterThree();  // "Called!"

// Execute before N calls
var beforeThree = _.before(3, function() {
  console.log('Called!');
});

beforeThree();  // "Called!"
beforeThree();  // "Called!"
beforeThree();  // nothing (returns last result)
```

### 6.5 Function Composition

```javascript
// Compose functions (right to left)
var processData = _.flowRight(
  function(s) { return s.toUpperCase(); },
  function(arr) { return arr.join(', '); },
  function(arr) { return arr.sort(); }
);

processData(['charlie', 'alice', 'bob']);
// 'ALICE, BOB, CHARLIE'

// Flow (left to right)
var processData2 = _.flow(
  function(arr) { return arr.sort(); },
  function(arr) { return arr.join(', '); },
  function(s) { return s.toUpperCase(); }
);

processData2(['charlie', 'alice', 'bob']);
// 'ALICE, BOB, CHARLIE'
```

---

## 7. Value Wrapping and Chaining

### 7.1 Implicit Chaining

```javascript
var users = [
  { name: 'Alice', age: 25, active: true },
  { name: 'Bob', age: 30, active: false },
  { name: 'Carol', age: 35, active: true }
];

// Methods that return collections stay wrapped
// Methods that return single values unwrap automatically
var result = _(users)
  .filter('active')
  .map('name')
  .head();  // Returns 'Alice' (unwrapped)
```

### 7.2 Explicit Chaining

```javascript
// Use chain() for explicit control
var result = _.chain(users)
  .filter('active')
  .map('name')
  .head()
  .value();  // Must call value() to unwrap
// 'Alice'
```

### 7.3 Lazy Evaluation

```javascript
// Chain is lazy - operations deferred until value() called
var numbers = _.range(1000000);

var result = _.chain(numbers)
  .map(function(n) { return n * 2; })
  .filter(function(n) { return n % 3 === 0; })
  .take(5)
  .value();
// Only processes elements until 5 found
```

### 7.4 Tap and Thru

```javascript
// Tap for side effects without affecting value
_.chain([1, 2, 3])
  .map(function(n) { return n * 2; })
  .tap(function(arr) { console.log('After map:', arr); })
  .filter(function(n) { return n > 2; })
  .value();
// Logs: "After map: [2, 4, 6]"
// Returns: [4, 6]

// Thru for transformations
_.chain([1, 2, 3])
  .map(function(n) { return n * 2; })
  .thru(function(arr) { return arr.reverse(); })
  .value();
// [6, 4, 2]
```

---

## 8. Template System

### 8.1 Basic Templates

```javascript
// Interpolation
var compiled = _.template('Hello <%= name %>!');
compiled({ name: 'World' });
// 'Hello World!'

// HTML escaping
var compiled = _.template('Hello <%- name %>!');
compiled({ name: '<script>alert("xss")</script>' });
// 'Hello &lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;!'
```

### 8.2 Template Logic

```javascript
var template = _.template(
  '<% if (user.active) { %>' +
    '<p>Welcome, <%= user.name %>!</p>' +
  '<% } else { %>' +
    '<p>Please activate your account.</p>' +
  '<% } %>'
);

template({ user: { name: 'Alice', active: true } });
// '<p>Welcome, Alice!</p>'
```

### 8.3 Loops in Templates

```javascript
var template = _.template(
  '<ul>' +
    '<% items.forEach(function(item) { %>' +
      '<li><%= item %></li>' +
    '<% }); %>' +
  '</ul>'
);

template({ items: ['Apple', 'Banana', 'Cherry'] });
// '<ul><li>Apple</li><li>Banana</li><li>Cherry</li></ul>'
```

### 8.4 Custom Delimiters

```javascript
_.templateSettings.interpolate = /\{\{(.+?)\}\}/g;

var template = _.template('Hello {{ name }}!');
template({ name: 'World' });
// 'Hello World!'

// Reset to default
_.templateSettings.interpolate = /<%=([\s\S]+?)%>/g;
```

---

## 9. Functional Programming Variant

### 9.1 FP Basics

```javascript
// Import FP variant
var fp = require('utilitylib/fp');

// Data-last, auto-curried
var getNames = fp.map('name');
getNames(users);
// ['Alice', 'Bob', 'Carol']

// Compose pipelines
var getActiveNames = fp.pipe(
  fp.filter({ active: true }),
  fp.map('name')
);

getActiveNames(users);
// ['Alice', 'Carol']
```

### 9.2 Currying in FP

```javascript
// All functions are auto-curried
var add = fp.add;
var add10 = add(10);
add10(5);
// 15

var map = fp.map;
var double = map(function(n) { return n * 2; });
double([1, 2, 3]);
// [2, 4, 6]
```

### 9.3 Placeholder

```javascript
// Use placeholder for argument position
var divide = fp.divide;
var half = divide(fp.__, 2);
half(10);
// 5
```

### 9.4 Immutability

```javascript
var arr = [1, 2, 3];
var result = fp.reverse(arr);
// result is [3, 2, 1]
// arr is still [1, 2, 3] (not mutated)
```

---

## 10. Library Extension

### 10.1 Adding Custom Methods

```javascript
// Add custom method
_.mixin({
  capitalize2: function(string) {
    return string.charAt(0).toUpperCase() + string.slice(1).toLowerCase();
  }
});

// Use as static method
_.capitalize2('hELLO');
// 'Hello'

// Use in chains
_(['hello', 'world']).map(_.capitalize2).value();
// ['Hello', 'World']
```

### 10.2 noConflict Mode

```javascript
// If another library uses _
var myLib = _.noConflict();
// _ is restored to previous value
// myLib is the utility library
```

---

## 11. Module Loading Patterns

### 11.1 Full Import

```javascript
// CommonJS
var _ = require('utilitylib');

// ES Modules
import _ from 'utilitylib';
```

### 11.2 Cherry-pick Methods

```javascript
// CommonJS
var map = require('utilitylib/map');
var filter = require('utilitylib/filter');

// ES Modules
import { map, filter } from 'utilitylib';
```

### 11.3 Category Import

```javascript
// Import by category
var array = require('utilitylib/array');
var object = require('utilitylib/object');
```

---

## 12. Common Patterns

### 12.1 Data Transformation Pipeline

```javascript
var rawData = [
  { date: '2023-01-15', amount: 100, category: 'food' },
  { date: '2023-01-16', amount: 50, category: 'transport' },
  { date: '2023-01-15', amount: 75, category: 'food' }
];

var summary = _.chain(rawData)
  .groupBy('date')
  .mapValues(function(items) {
    return _.sumBy(items, 'amount');
  })
  .toPairs()
  .sortBy(0)
  .fromPairs()
  .value();
// { '2023-01-15': 175, '2023-01-16': 50 }
```

### 12.2 Safe Property Access

```javascript
// Safely access nested properties
function getUserCity(user) {
  return _.get(user, 'address.city', 'Unknown');
}

getUserCity({ name: 'Alice' });
// 'Unknown'

getUserCity({ name: 'Bob', address: { city: 'NYC' } });
// 'NYC'
```

### 12.3 Debounced Search

```javascript
var searchInput = document.getElementById('search');
var search = _.debounce(function(query) {
  // API call here
  console.log('Searching:', query);
}, 300);

searchInput.addEventListener('input', function(e) {
  search(e.target.value);
});
```

### 12.4 Memoized Computation

```javascript
var expensiveCalculation = _.memoize(function(params) {
  // Complex calculation
  return params.reduce(function(a, b) { return a + b; }, 0);
}, function(params) {
  return JSON.stringify(params);  // Custom cache key
});
```

---

## 13. Best Practices

### 13.1 Prefer Iteratee Shorthand

```javascript
// Instead of
_.map(users, function(u) { return u.name; });

// Use
_.map(users, 'name');
```

### 13.2 Use Chaining for Complex Transformations

```javascript
// Instead of nested calls
_.map(_.filter(_.sortBy(users, 'age'), 'active'), 'name');

// Use chaining
_.chain(users)
  .sortBy('age')
  .filter('active')
  .map('name')
  .value();
```

### 13.3 Prefer Non-Mutating Methods

```javascript
// Instead of mutating
_.pull(array, value);

// Prefer non-mutating
var newArray = _.without(array, value);
```

### 13.4 Use FP Variant for Functional Style

```javascript
// Standard
var result = _.filter(users, function(u) { return u.active; });

// FP (more composable)
var filterActive = fp.filter({ active: true });
var result = filterActive(users);
```

### 13.5 Be Mindful of Performance

```javascript
// For large arrays, consider lazy evaluation
_.chain(hugeArray)
  .map(transform)
  .filter(predicate)
  .take(10)  // Only processes until 10 found
  .value();
```

---

## Summary

This guide covers the primary usage patterns for the utility library. For detailed function specifications, refer to API_REFERENCE.md. For edge case handling, refer to SPECIFICATION.md and AMBIGUITIES_ASSUMPTIONS.md.
