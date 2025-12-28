# JavaScript Utility Library Specification

## 1. Problem Statement & Scope Boundaries

### 1.1 Problem Statement

JavaScript developers need a comprehensive, consistent, and performant utility library that:
- Simplifies common operations on arrays, objects, strings, and functions
- Provides consistent behavior across different JavaScript environments
- Offers both mutable and immutable programming paradigms
- Supports modern module systems while maintaining backward compatibility
- Handles edge cases and type coercion consistently

### 1.2 Scope Boundaries

#### In Scope

- Array manipulation functions (chunk, compact, concat, difference, drop, etc.)
- Object manipulation functions (assign, clone, get, set, pick, omit, etc.)
- Collection iteration functions (forEach, map, filter, reduce, find, etc.)
- String manipulation functions (camelCase, capitalize, trim, pad, etc.)
- Function utilities (debounce, throttle, memoize, curry, bind, etc.)
- Type checking functions (isArray, isObject, isString, isEmpty, etc.)
- Math utilities (add, ceil, floor, max, min, sum, etc.)
- Value comparison functions (eq, isEqual, isMatch, etc.)
- Template system for string interpolation
- Method chaining through value wrapping
- Functional programming variant with currying and argument reordering

#### Out of Scope

- DOM manipulation
- AJAX/HTTP requests
- Promise polyfills
- Date manipulation beyond basic timestamp retrieval
- Internationalization (i18n)
- Cryptographic operations

### 1.3 Version Compatibility

- Target ECMAScript: ES5 as baseline, with feature detection for ES6+
- Node.js: 4.0.0 and later
- Browsers: Modern browsers (Chrome, Firefox, Safari, Edge) and IE11 with limitations

## 2. External Interfaces

### 2.1 Module Export Formats

#### 2.1.1 Global (Browser)

```
window._ = library
```

When loaded via `<script>` tag, the library exposes itself as `_` on the global object.

#### 2.1.2 AMD

```
define(['lodash'], function(_) {
  // use _
});
```

The library registers as an anonymous AMD module.

#### 2.1.3 CommonJS

```
var _ = require('library');
```

The library exports as `module.exports`.

#### 2.1.4 ES Modules

```
import _ from 'library';
import { map, filter } from 'library';
```

The library provides both default and named exports.

### 2.2 Public API Structure

The library exposes functions directly on the main export:

```
_.functionName(args)
```

Static properties:
- `_.VERSION` - String containing the semantic version
- `_.templateSettings` - Object containing default template settings

### 2.3 Value Wrapping/Chaining API

#### 2.3.1 Implicit Chaining

```
_(value).methodName(args)
```

When called as a function, `_()` creates a wrapped value supporting method chaining. Methods that return single values automatically unwrap.

#### 2.3.2 Explicit Chaining

```
_.chain(value).methodName(args).value()
```

Creates an explicitly chained sequence. Requires `.value()` to unwrap.

#### 2.3.3 Lazy Evaluation

Chained sequences use lazy evaluation where possible, deferring computation until `.value()` is called.

### 2.4 Functional Programming Variant

The FP variant provides:
- All methods with fixed arity
- Iteratee-first, data-last argument order
- Auto-curried functions
- Immutable methods (no mutation of inputs)
- Placeholder support for partial application

```
_.fp.map(iteratee)(collection)
_.fp.map(iteratee, collection)
```

### 2.5 Template System

```
_.template(templateString, [options])
```

Returns a compiled template function.

#### 2.5.1 Default Delimiters

| Delimiter | Purpose |
|-----------|---------|
| `<%= %>` | Interpolate value |
| `<%- %>` | Interpolate and HTML-escape |
| `<% %>` | Evaluate JavaScript code |

#### 2.5.2 Template Settings

```
_.templateSettings = {
  escape: /<%-([\s\S]+?)%>/g,
  evaluate: /<%([\s\S]+?)%>/g,
  interpolate: /<%=([\s\S]+?)%>/g,
  variable: undefined,
  imports: { _: library }
}
```

### 2.6 Library Extension

#### 2.6.1 Mixin

```
_.mixin([object], source, [options])
```

Adds source methods to the library. When `object` is omitted, adds to `_`.

Options:
- `chain` (boolean, default: true) - Whether methods are chainable

#### 2.6.2 noConflict

```
var myLib = _.noConflict()
```

Restores the previous `_` value and returns the library reference.

#### 2.6.3 runInContext

```
var customLodash = _.runInContext(context)
```

Creates a new library instance with the given context.

### 2.7 Function Categories

#### Array Functions
`chunk`, `compact`, `concat`, `difference`, `differenceBy`, `differenceWith`, `drop`, `dropRight`, `dropRightWhile`, `dropWhile`, `fill`, `findIndex`, `findLastIndex`, `first`/`head`, `flatten`, `flattenDeep`, `flattenDepth`, `fromPairs`, `indexOf`, `initial`, `intersection`, `intersectionBy`, `intersectionWith`, `join`, `last`, `lastIndexOf`, `nth`, `pull`, `pullAll`, `pullAllBy`, `pullAllWith`, `pullAt`, `remove`, `reverse`, `slice`, `sortedIndex`, `sortedIndexBy`, `sortedIndexOf`, `sortedLastIndex`, `sortedLastIndexBy`, `sortedLastIndexOf`, `sortedUniq`, `sortedUniqBy`, `tail`, `take`, `takeRight`, `takeRightWhile`, `takeWhile`, `union`, `unionBy`, `unionWith`, `uniq`, `uniqBy`, `uniqWith`, `unzip`, `unzipWith`, `without`, `xor`, `xorBy`, `xorWith`, `zip`, `zipObject`, `zipObjectDeep`, `zipWith`

#### Collection Functions
`countBy`, `each`/`forEach`, `eachRight`/`forEachRight`, `every`, `filter`, `find`, `findLast`, `flatMap`, `flatMapDeep`, `flatMapDepth`, `groupBy`, `includes`, `invokeMap`, `keyBy`, `map`, `orderBy`, `partition`, `reduce`, `reduceRight`, `reject`, `sample`, `sampleSize`, `shuffle`, `size`, `some`, `sortBy`

#### Date Functions
`now`

#### Function Functions
`after`, `ary`, `before`, `bind`, `bindKey`, `curry`, `curryRight`, `debounce`, `defer`, `delay`, `flip`, `memoize`, `negate`, `once`, `overArgs`, `partial`, `partialRight`, `rearg`, `rest`, `spread`, `throttle`, `unary`, `wrap`

#### Lang Functions
`castArray`, `clone`, `cloneDeep`, `cloneDeepWith`, `cloneWith`, `conformsTo`, `eq`, `gt`, `gte`, `isArguments`, `isArray`, `isArrayBuffer`, `isArrayLike`, `isArrayLikeObject`, `isBoolean`, `isBuffer`, `isDate`, `isElement`, `isEmpty`, `isEqual`, `isEqualWith`, `isError`, `isFinite`, `isFunction`, `isInteger`, `isLength`, `isMap`, `isMatch`, `isMatchWith`, `isNaN`, `isNative`, `isNil`, `isNull`, `isNumber`, `isObject`, `isObjectLike`, `isPlainObject`, `isRegExp`, `isSafeInteger`, `isSet`, `isString`, `isSymbol`, `isTypedArray`, `isUndefined`, `isWeakMap`, `isWeakSet`, `lt`, `lte`, `toArray`, `toFinite`, `toInteger`, `toLength`, `toNumber`, `toPlainObject`, `toSafeInteger`, `toString`

#### Math Functions
`add`, `ceil`, `divide`, `floor`, `max`, `maxBy`, `mean`, `meanBy`, `min`, `minBy`, `multiply`, `round`, `subtract`, `sum`, `sumBy`

#### Number Functions
`clamp`, `inRange`, `random`

#### Object Functions
`assign`, `assignIn`/`extend`, `assignInWith`/`extendWith`, `assignWith`, `at`, `create`, `defaults`, `defaultsDeep`, `entries`/`toPairs`, `entriesIn`/`toPairsIn`, `findKey`, `findLastKey`, `forIn`, `forInRight`, `forOwn`, `forOwnRight`, `functions`, `functionsIn`, `get`, `has`, `hasIn`, `invert`, `invertBy`, `invoke`, `keys`, `keysIn`, `mapKeys`, `mapValues`, `merge`, `mergeWith`, `omit`, `omitBy`, `pick`, `pickBy`, `result`, `set`, `setWith`, `transform`, `unset`, `update`, `updateWith`, `values`, `valuesIn`

#### Seq Functions
`chain`, `tap`, `thru`

#### String Functions
`camelCase`, `capitalize`, `deburr`, `endsWith`, `escape`, `escapeRegExp`, `kebabCase`, `lowerCase`, `lowerFirst`, `pad`, `padEnd`, `padStart`, `parseInt`, `repeat`, `replace`, `snakeCase`, `split`, `startCase`, `startsWith`, `template`, `toLower`, `toUpper`, `trim`, `trimEnd`, `trimStart`, `truncate`, `unescape`, `upperCase`, `upperFirst`, `words`

#### Util Functions
`attempt`, `bindAll`, `cond`, `conforms`, `constant`, `defaultTo`, `flow`, `flowRight`, `identity`, `iteratee`, `matches`, `matchesProperty`, `method`, `methodOf`, `mixin`, `noConflict`, `noop`, `nthArg`, `over`, `overEvery`, `overSome`, `property`, `propertyOf`, `range`, `rangeRight`, `runInContext`, `stubArray`, `stubFalse`, `stubObject`, `stubString`, `stubTrue`, `times`, `toPath`, `uniqueId`

## 3. Behavioral Contracts

### 3.1 Preconditions

#### 3.1.1 General Preconditions

- Functions accept `null` and `undefined` gracefully (typically returning empty results or the input)
- Collection functions work with arrays and array-like objects
- Object functions work with plain objects and object-like values
- Iteratee functions accept shorthand syntaxes

#### 3.1.2 Type-Specific Preconditions

| Input Type | Expected Behavior |
|------------|-------------------|
| `null` | Treated as empty; return empty result or `null` |
| `undefined` | Treated as empty; return empty result or `undefined` |
| Array | Processed as collection |
| Object | Processed as collection of key-value pairs |
| String | May be treated as array of characters |
| Number | Converted as needed |
| Function | Executed as callback/iteratee |

### 3.2 Postconditions

#### 3.2.1 Return Value Guarantees

- Functions document their return type
- Collection transformations return arrays
- Object transformations return objects
- Predicates return booleans
- Math operations return numbers (or `NaN`)

#### 3.2.2 Side Effects

| Method Category | Side Effect |
|-----------------|-------------|
| Most methods | No side effects (pure) |
| `fill`, `pull*`, `remove`, `reverse` | Mutate input array |
| `assign*`, `defaults*`, `merge*`, `set*`, `unset`, `update*` | Mutate target object |

### 3.3 Invariants

#### 3.3.1 Type Coercion Rules

- Strings to arrays: Split into characters (respecting Unicode)
- Numbers to integers: Use `Math.trunc` behavior
- Values to booleans: JavaScript truthiness rules apply
- Values to strings: Use `String()` coercion, except `null`/`undefined` → `''`

#### 3.3.2 Equality Semantics

The library uses **SameValueZero** equality by default:
- `NaN` equals `NaN` (unlike strict equality)
- `+0` equals `-0`
- Otherwise, strict equality (`===`)

Custom comparators can override this behavior.

#### 3.3.3 Iteration Order

- Array iteration: Index order (0 to length-1)
- Object iteration: Own enumerable string keys, then own enumerable symbol keys
- Map/Set iteration: Insertion order

#### 3.3.4 Immutability Guarantees

- Methods that return new collections do not modify inputs
- Exception: Methods explicitly documented as mutating
- FP variant: All methods are immutable

### 3.4 Error Cases

#### 3.4.1 Thrown Errors

| Condition | Error Type |
|-----------|------------|
| Non-function passed to function utilities | `TypeError` |
| Invalid template variable name | `Error` |
| Invalid template syntax | `Error` |

#### 3.4.2 Silent Failures

Most invalid inputs result in graceful handling rather than errors:
- Non-array to array methods → Treat as empty or convert
- Non-object to object methods → Return empty or convert
- Out-of-bounds indices → Return `undefined`
- Invalid paths → Return `undefined` for get, no-op for set

### 3.5 Edge Cases

#### 3.5.1 Null and Undefined Handling

```
_.map(null, identity) → []
_.keys(undefined) → []
_.get(null, 'a.b') → undefined
_.size(null) → 0
```

#### 3.5.2 NaN Handling

```
_.isNaN(NaN) → true
_.isNaN(undefined) → false (unlike native isNaN)
_.eq(NaN, NaN) → true (SameValueZero)
_.indexOf([NaN], NaN) → 0 (finds NaN)
```

#### 3.5.3 Infinity Handling

```
_.isFinite(Infinity) → false
_.clamp(Infinity, 0, 100) → 100
_.toInteger(Infinity) → MAX_INTEGER (1.7976931348623157e+308)
```

#### 3.5.4 Empty Collections

```
_.map([], identity) → []
_.reduce([], add) → undefined
_.reduce([], add, 0) → 0
_.first([]) → undefined
_.max([]) → undefined
```

#### 3.5.5 Sparse Arrays

```
_.map([1, , 3], identity) → [1, undefined, 3]
_.compact([1, , 3]) → [1, 3]
_.filter([1, , 3], Boolean) → [1, 3]
```

#### 3.5.6 Circular References

```
var obj = { a: 1 };
obj.self = obj;
_.cloneDeep(obj) → { a: 1, self: [Circular] }
_.isEqual(obj, obj) → true
```

The library handles circular references in clone and comparison operations by tracking seen objects.

## 4. Data Model

### 4.1 Serialization

The library does not perform serialization. Data structures remain as JavaScript values.

### 4.2 Type System

#### 4.2.1 Type Categories

| Category | Types |
|----------|-------|
| Primitives | `null`, `undefined`, `boolean`, `number`, `string`, `symbol`, `bigint` |
| Objects | Plain objects, arrays, functions, dates, regexps, errors, maps, sets, etc. |
| Array-like | Objects with numeric `length` and indexed elements |

#### 4.2.2 Type Detection

Type detection uses `Object.prototype.toString` for reliable cross-realm identification:
- `[object Array]`, `[object Object]`, `[object Function]`, etc.

### 4.3 Property Paths

Property paths can be specified as:
- Dot-notation string: `'a.b.c'`
- Bracket-notation string: `'a[0].b'`
- Array of path segments: `['a', 0, 'b']`

Path parsing handles:
- Nested properties: `a.b.c`
- Array indices: `a[0]`, `a.0`
- Quoted keys: `a["b.c"]`, `a['b.c']`
- Escaped characters in paths

## 5. Performance & Resource Envelopes

### 5.1 Time Complexity

| Operation Type | Complexity |
|----------------|------------|
| Property access | O(1) |
| Array iteration | O(n) |
| Object iteration | O(n) |
| Sorting | O(n log n) |
| Set operations (union, intersection, difference) | O(n + m) with hash optimization |
| Deep comparison | O(n) where n = total nested properties |
| Deep cloning | O(n) where n = total nested properties |

### 5.2 Space Complexity

| Operation | Space |
|-----------|-------|
| Map/filter/reduce | O(n) for new array |
| Clone | O(n) for new object graph |
| Chained operations | O(1) for lazy operations, O(n) for materialized |
| Memoization | O(k) where k = cache entries |

### 5.3 Optimization Thresholds

- **Large array size**: 200+ elements triggers hash-based optimizations
- **Memoize cache**: Maximum 500 entries by default
- **Lazy evaluation**: Chained `map` + `filter` + `take` optimizes to single pass

### 5.4 Memory Ceilings

- Memoize cache: Configurable via `_.memoize.Cache`
- No explicit memory limits; relies on JavaScript engine limits

## 6. Interoperability Constraints

### 6.1 Standards Compliance

- ECMAScript 5.1 as baseline
- ECMAScript 6+ features used when available (Symbol, Map, Set, etc.)
- Unicode-aware string operations

### 6.2 Environment Detection

The library detects and adapts to:
- Node.js vs browser environment
- AMD loader presence
- CommonJS module system
- ES module support
- Global object (`window`, `global`, `self`, `globalThis`)

### 6.3 Feature Detection

Features detected at runtime:
- `Symbol` and `Symbol.iterator`
- `Map`, `Set`, `WeakMap`, `WeakSet`
- `ArrayBuffer`, `DataView`, typed arrays
- `Proxy`
- `Promise`

## 7. Security Properties

### 7.1 Input Validation

- Property paths validated to prevent prototype pollution
- Template variable names validated against reserved patterns
- Array indices validated as non-negative integers

### 7.2 Prototype Pollution Prevention

- `__proto__` paths are handled safely
- `constructor` and `prototype` access is controlled
- Object merging operations protect against pollution

### 7.3 Template Security

- `escape` delimiter HTML-escapes: `&`, `<`, `>`, `"`, `'`
- Template compilation validates variable names
- Forbidden characters in variable names: `()=,{}[]/` and whitespace

### 7.4 Safe Defaults

- Methods do not execute arbitrary code unless explicitly designed to (like `template`)
- Callbacks receive only intended arguments
- No automatic code evaluation on untrusted input

## 8. Test Suite Specification

### 8.1 Test Categories

#### 8.1.1 Unit Tests

Each function requires tests for:
- Normal inputs with expected outputs
- Empty inputs
- Null/undefined inputs
- Type coercion scenarios
- Return type verification

#### 8.1.2 Edge Case Tests

- Sparse arrays
- Circular references
- Large inputs (200+ elements)
- Unicode strings (emoji, combining marks)
- Special numeric values (NaN, Infinity, -0)

#### 8.1.3 Integration Tests

- Chaining operations
- FP variant behavior
- Module loading formats
- Cross-realm objects (from iframes, VMs)

### 8.2 Property-Based Testing

For applicable functions:
- `map(collection, identity)` equals `collection` (as array)
- `filter(collection, () => true)` equals original
- `reverse(reverse(array))` equals original
- `flatten(flatten(array))` equals `flattenDeep` for depth 2

### 8.3 Coverage Requirements

- Statement coverage: 90%+
- Branch coverage: 85%+
- Function coverage: 100%

## 9. Prohibited Content Checklist

This specification was written independently. Implementers must:

- [ ] NOT copy source code from existing implementations
- [ ] NOT copy verbatim documentation
- [ ] NOT copy test cases directly
- [ ] NOT use original variable/function names unless part of public API
- [ ] NOT copy internal implementation algorithms
- [ ] NOT reference original error messages

Allowed:
- Public API names (function names, parameter names from documentation)
- Behavioral specifications derived from documentation
- ECMAScript standard algorithms

---

## Appendix A: Iteratee Shorthand Reference

| Shorthand | Input | Equivalent |
|-----------|-------|------------|
| Property | `'name'` | `obj => obj.name` |
| Property Path | `'a.b.c'` | `obj => obj.a.b.c` |
| Matches | `{ active: true }` | `obj => obj.active === true` |
| MatchesProperty | `['name', 'John']` | `obj => obj.name === 'John'` |

## Appendix B: Template Quick Reference

| Syntax | Purpose | Output |
|--------|---------|--------|
| `<%= value %>` | Interpolate | Raw value |
| `<%- value %>` | Escape | HTML-escaped value |
| `<% code %>` | Evaluate | (none) |
| `<% print(value) %>` | Print | Raw value |

## Appendix C: SameValueZero Algorithm

```
SameValueZero(x, y):
  1. If Type(x) differs from Type(y), return false
  2. If Type(x) is Number:
     a. If x is NaN and y is NaN, return true
     b. If x is +0 and y is -0, return true
     c. If x is -0 and y is +0, return true
     d. If x equals y, return true
     e. Return false
  3. Return SameValueNonNumber(x, y)
```
