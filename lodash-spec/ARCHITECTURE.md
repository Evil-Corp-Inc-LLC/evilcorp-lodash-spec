# Architecture Document

## 1. Overview

This document describes the high-level architecture for implementing a comprehensive JavaScript utility library. The library provides 300+ functions organized into logical categories, with support for method chaining, functional programming paradigms, and multiple module formats.

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Public API                                │
│  (_.function, _.chain, _.mixin, _.templateSettings, etc.)       │
├─────────────────────────────────────────────────────────────────┤
│                     Wrapper/Chaining Layer                       │
│  (LodashWrapper, LazyWrapper, lazy evaluation, sequences)       │
├─────────────────────────────────────────────────────────────────┤
│                     Core Function Categories                     │
│  ┌─────────┐ ┌────────────┐ ┌────────┐ ┌──────────┐ ┌────────┐ │
│  │  Array  │ │ Collection │ │Function│ │   Lang   │ │ Object │ │
│  └─────────┘ └────────────┘ └────────┘ └──────────┘ └────────┘ │
│  ┌─────────┐ ┌────────────┐ ┌────────┐ ┌──────────┐ ┌────────┐ │
│  │  Math   │ │   Number   │ │ String │ │   Util   │ │  Date  │ │
│  └─────────┘ └────────────┘ └────────┘ └──────────┘ └────────┘ │
├─────────────────────────────────────────────────────────────────┤
│                     Internal Utilities                           │
│  ┌────────────┐ ┌──────────────┐ ┌──────────────┐ ┌───────────┐│
│  │  Iteratee  │ │    Clone     │ │   Equality   │ │Type Check ││
│  │   System   │ │    System    │ │    System    │ │  System   ││
│  └────────────┘ └──────────────┘ └──────────────┘ └───────────┘│
│  ┌────────────┐ ┌──────────────┐ ┌──────────────┐ ┌───────────┐│
│  │   Path     │ │   String     │ │    Cache     │ │  Context  ││
│  │  Parsing   │ │   Parsing    │ │    System    │ │  System   ││
│  └────────────┘ └──────────────┘ └──────────────┘ └───────────┘│
├─────────────────────────────────────────────────────────────────┤
│                    Module Export Layer                           │
│           (UMD, CommonJS, ES Modules, AMD, Global)              │
└─────────────────────────────────────────────────────────────────┘
```

## 3. Core Components

### 3.1 Wrapper System

The wrapper system enables method chaining by wrapping values in objects that expose library methods.

#### 3.1.1 Base Wrapper

```
BaseLodash
├── prototype: Contains chainable method wrappers
├── __wrapped__: The wrapped value
├── __actions__: Array of deferred method calls
└── __chain__: Boolean indicating explicit chaining
```

#### 3.1.2 LodashWrapper

The main wrapper class for implicit chaining:

**Properties:**
- `__wrapped__`: The value being wrapped
- `__actions__`: Array of `{ func, args, thisArg }` objects
- `__chain__`: Whether explicit chaining is enabled
- `__index__`: Current iteration index (for iterators)
- `__values__`: Cached array for iteration

**Methods:**
- Methods that return primitives automatically unwrap
- Methods that return collections remain wrapped
- `value()` forces unwrapping

#### 3.1.3 LazyWrapper

Extends LodashWrapper for lazy evaluation:

**Properties:**
- `__filtered__`: Whether filtering has been applied
- `__iteratees__`: Array of iteratee functions
- `__takeCount__`: Number of elements to take
- `__views__`: Array of start/end views for slicing

**Lazy-Enabled Methods:**
- `drop`, `dropRight`, `dropRightWhile`, `dropWhile`
- `filter`, `map`, `reject`
- `slice`, `take`, `takeRight`, `takeRightWhile`, `takeWhile`

**Optimization:**
- Chained `map` + `filter` + `take` executes in single pass
- Shortcut fusion for compatible method chains

### 3.2 Iteratee System

The iteratee system converts shorthand syntaxes into functions.

#### 3.2.1 Shorthand Types

| Type | Input | Resolved Function |
|------|-------|-------------------|
| Function | `fn` | `fn` (passed through) |
| String | `'name'` | Property accessor |
| Array | `['name', 'value']` | MatchesProperty predicate |
| Object | `{ key: value }` | Matches predicate |
| null/undefined | | Identity function |

#### 3.2.2 Iteratee Resolution

```
getIteratee(value, arity):
  1. If value is function, return value (optionally capped to arity)
  2. If value is string, return property(value)
  3. If value is array, return matchesProperty(value[0], value[1])
  4. If value is object, return matches(value)
  5. Return identity function
```

#### 3.2.3 Arity Capping

For performance, iteratees may be capped to their expected arity:
- Most iteratees: 1 argument (value)
- `reduce`/`reduceRight` iteratees: 4 arguments (acc, value, index, collection)
- `transform` iteratee: 4 arguments

### 3.3 Equality System

The equality system handles deep comparison of values.

#### 3.3.1 SameValueZero

Default equality comparison:
```
sameValueZero(a, b):
  return a === b || (a !== a && b !== b)  // Handles NaN
```

#### 3.3.2 Deep Equality

```
isEqual(a, b):
  1. If sameValueZero(a, b), return true
  2. If types differ, return false
  3. Handle by type:
     - Arrays: Compare length, then elements recursively
     - Objects: Compare keys, then values recursively
     - Maps: Compare entries
     - Sets: Compare values
     - RegExps: Compare source and flags
     - Dates: Compare time values
     - Errors: Compare name and message
     - Buffers/TypedArrays: Compare byte content
  4. Track seen objects to handle circular references
  5. Return comparison result
```

#### 3.3.3 Partial Matching

```
isMatch(object, source):
  For each key in source:
    If object[key] not deeply equal to source[key], return false
  Return true
```

### 3.4 Type Checking System

#### 3.4.1 Type Tags

Uses `Object.prototype.toString` for reliable type detection:

```
getTag(value):
  return Object.prototype.toString.call(value)
  // Returns "[object Type]"
```

#### 3.4.2 Type Constants

```
Tags:
  '[object Arguments]'
  '[object Array]'
  '[object ArrayBuffer]'
  '[object Boolean]'
  '[object Date]'
  '[object Error]'
  '[object Function]'
  '[object GeneratorFunction]'
  '[object Map]'
  '[object Number]'
  '[object Object]'
  '[object RegExp]'
  '[object Set]'
  '[object String]'
  '[object Symbol]'
  '[object WeakMap]'
  '[object WeakSet]'
  ... (typed arrays, etc.)
```

#### 3.4.3 Hybrid Detection

Some checks combine multiple strategies:
- `isArray`: Use `Array.isArray` if available
- `isBuffer`: Check for `Buffer.isBuffer` in Node.js
- `isTypedArray`: Check constructor and prototype

### 3.5 Clone System

#### 3.5.1 Shallow Clone

```
clone(value):
  1. If primitive, return value
  2. If array, return [...value]
  3. If buffer, copy buffer
  4. If typed array, copy underlying buffer
  5. If plain object, copy own enumerable properties
  6. Return cloned value
```

#### 3.5.2 Deep Clone

```
cloneDeep(value, customizer, stack):
  1. If primitive, return value
  2. Check stack for circular reference, return if found
  3. Add to stack
  4. Create shallow clone
  5. Recursively clone each property/element
  6. Return cloned value
```

#### 3.5.3 Cloneable Types

| Type | Clone Strategy |
|------|----------------|
| Primitives | Return directly |
| Arrays | Copy elements |
| Plain objects | Copy own properties |
| Buffers | Copy buffer data |
| Typed arrays | Copy underlying buffer |
| Maps | Create new Map, clone entries |
| Sets | Create new Set, clone values |
| RegExps | Create new RegExp with same pattern/flags |
| Dates | Create new Date with same time |
| Symbols | Return directly (cannot clone) |
| Functions | Return directly (cannot clone) |
| Errors | Return directly (cannot clone) |
| DOM elements | Return directly (cannot clone) |

### 3.6 Template System

#### 3.6.1 Template Compilation

```
template(string, options):
  1. Merge options with templateSettings
  2. Create evaluation function source:
     a. Process escape delimiters → HTML-escaped output
     b. Process interpolate delimiters → raw output
     c. Process evaluate delimiters → code execution
  3. Compile source to function
  4. Return compiled function
```

#### 3.6.2 Delimiter Processing

```
Process string for delimiters:
  For each match:
    - <%- expr %>: Append escaped result of expr
    - <%= expr %>: Append result of expr
    - <% code %>: Append code to function body
```

#### 3.6.3 Security

- Validate variable names against forbidden characters
- HTML-escape special characters in escape mode
- Prevent code injection through careful string handling

### 3.7 Property Path System

#### 3.7.1 Path Parsing

```
stringToPath(string):
  Parse property path string into array of keys
  Handle:
    - Dot notation: 'a.b.c' → ['a', 'b', 'c']
    - Bracket notation: 'a[0].b' → ['a', '0', 'b']
    - Quoted keys: 'a["b.c"]' → ['a', 'b.c']
    - Escaped characters
```

#### 3.7.2 Path Operations

```
get(object, path, defaultValue):
  1. Parse path if string
  2. Walk path segments
  3. Return value or defaultValue

set(object, path, value):
  1. Parse path if string
  2. Create intermediate objects/arrays as needed
  3. Set value at path

has(object, path):
  1. Parse path if string
  2. Walk path segments
  3. Return true if all segments exist
```

### 3.8 Cache System

#### 3.8.1 MapCache

Used by `memoize` and internal operations:

```
MapCache:
  Properties:
    __data__: { hash: Hash, map: Map/ListCache, string: Hash }
  
  Methods:
    get(key): Retrieve cached value
    set(key, value): Store value
    has(key): Check existence
    delete(key): Remove entry
    clear(): Remove all entries
```

#### 3.8.2 Cache Key Types

| Key Type | Storage |
|----------|---------|
| string (not __proto__) | hash |
| number, symbol, object | map |
| __proto__ | string hash |

#### 3.8.3 ListCache (Fallback)

When Map is unavailable:
```
ListCache:
  __data__: Array of [key, value] pairs
  Linear search for operations
```

## 4. Module Organization

### 4.1 Function Categories

```
/
├── array/           # Array manipulation
├── collection/      # Collection iteration
├── date/           # Date utilities
├── function/       # Function manipulation
├── lang/           # Type checking and conversion
├── math/           # Mathematical operations
├── number/         # Number utilities
├── object/         # Object manipulation
├── seq/            # Sequence/chaining
├── string/         # String manipulation
└── util/           # General utilities
```

### 4.2 Internal Modules

```
_internal/
├── baseXxx.js      # Base implementations (no guard checks)
├── createXxx.js    # Factory functions
├── getXxx.js       # Getter utilities
├── isXxx.js        # Type checks
└── xxxCache.js     # Cache implementations
```

## 5. Chaining Architecture

### 5.1 Implicit vs Explicit Chaining

**Implicit Chaining** (default):
```
_(array).filter(fn).map(fn).first()
// Automatically unwraps for methods returning single values
```

**Explicit Chaining** (`chain()`):
```
_.chain(array).filter(fn).map(fn).head().value()
// Always requires .value() to unwrap
```

### 5.2 Lazy Evaluation Flow

```
1. User calls: _(array).map(fn).filter(fn).take(5)
2. System builds LazyWrapper with:
   - __wrapped__: array
   - __iteratees__: [mapFn, filterFn]
   - __takeCount__: 5
3. On value() call:
   - Create iterator over wrapped array
   - For each element:
     a. Apply map function
     b. Apply filter function
     c. If passes, add to result
     d. If result.length >= takeCount, stop
4. Return result array
```

### 5.3 Shortcut Fusion

Compatible chains are fused for single-pass execution:

| Chain | Fusion |
|-------|--------|
| map + map | Single map with composed function |
| filter + filter | Single filter with AND predicate |
| map + take | Single pass with early exit |
| filter + take | Single pass with early exit |

## 6. Module Export Strategy

### 6.1 UMD Wrapper

```
(function(root, factory) {
  // AMD
  if (typeof define === 'function' && define.amd) {
    define([], factory);
  }
  // CommonJS
  else if (typeof exports === 'object') {
    module.exports = factory();
  }
  // Browser global
  else {
    root._ = factory();
  }
}(this, function() {
  // Library implementation
  return _;
}));
```

### 6.2 ES Module Export

```
export default _;
export { map, filter, reduce, ... };
```

### 6.3 Global Export

```
root._ = lodash;
```

## 7. Circular Reference Handling

### 7.1 Stack Tracking

Operations that recurse (clone, isEqual) use a stack to track seen objects:

```
function deepOperation(value, customizer, stack) {
  stack || (stack = new Stack);
  
  var stacked = stack.get(value);
  if (stacked) {
    return stacked;  // Return previously processed result
  }
  
  stack.set(value, result);
  // ... process recursively
}
```

### 7.2 Stack Implementation

```
Stack:
  __data__: ListCache initially, upgrades to MapCache at 200 entries
  
  Methods:
    get(key): Return cached result for object
    set(key, value): Store result for object
    has(key): Check if object seen
```

## 8. Performance Optimizations

### 8.1 Large Array Optimization

For arrays > 200 elements:
- Set operations (union, intersection, difference) use hash-based lookup
- `indexOf`/`includes` may use Set for O(1) lookup

### 8.2 Hot Function Detection

For frequently called functions:
- Track call count and timing
- After threshold (e.g., 800 calls in 16ms), optimize execution path

### 8.3 Native Method Usage

Prefer native methods when available and performant:
- `Array.isArray`
- `Object.keys`
- `Object.assign`
- `Array.prototype.slice`
- `String.prototype.split`

## 9. Security Considerations

### 9.1 Prototype Pollution Prevention

```
// Blocked paths
const blockedPaths = ['__proto__', 'constructor', 'prototype'];

function safeSet(object, path, value) {
  if (isBlockedPath(path)) {
    return object;  // Silently ignore
  }
  // ... proceed with set
}
```

### 9.2 Template Security

```
// Forbidden variable name characters
const reForbidden = /[()=,{}\[\]\/\s]/;

function validateVariable(variable) {
  if (reForbidden.test(variable)) {
    throw new Error('Invalid variable option');
  }
}
```

### 9.3 Input Bounds

```
// Maximum safe array length
const MAX_ARRAY_LENGTH = 4294967295;
const MAX_SAFE_INTEGER = 9007199254740991;

function toLength(value) {
  return Math.min(Math.max(toInteger(value), 0), MAX_ARRAY_LENGTH);
}
```

## 10. Testing Architecture

### 10.1 Test Organization

```
test/
├── unit/
│   ├── array/
│   ├── collection/
│   ├── function/
│   └── ...
├── integration/
│   ├── chaining.test.js
│   ├── modules.test.js
│   └── fp.test.js
├── edge-cases/
│   ├── circular.test.js
│   ├── sparse-arrays.test.js
│   └── unicode.test.js
└── compatibility/
    ├── node.test.js
    ├── browser.test.js
    └── cross-realm.test.js
```

### 10.2 Test Categories

- **Unit tests**: Individual function behavior
- **Integration tests**: Chaining, module loading
- **Edge case tests**: Null, undefined, NaN, circular refs
- **Compatibility tests**: Cross-environment behavior

## 11. Build System

### 11.1 Build Outputs

```
dist/
├── library.js           # Full UMD build
├── library.min.js       # Minified UMD build
├── library.core.js      # Core subset (~4KB)
├── library.core.min.js  # Minified core
├── library.fp.js        # FP variant
├── library.fp.min.js    # Minified FP
└── mapping.fp.js        # FP mapping data
```

### 11.2 Modular Build

```
# Per-method packages
lodash.map/
lodash.filter/
lodash.reduce/
...

# Category packages
lodash/array
lodash/object
lodash/string
...
```

## 12. Dependencies

### 12.1 Runtime Dependencies

None - the library is self-contained.

### 12.2 Dev Dependencies (Suggested)

- Build: Bundler (Webpack, Rollup, or similar)
- Testing: Test framework (Jest, Mocha, or similar)
- Minification: Terser or UglifyJS
- Linting: ESLint with appropriate config

## 13. Extension Points

### 13.1 Mixin

```
_.mixin({
  customMethod: function(value) {
    return transform(value);
  }
});

// Now available as _.customMethod() and _(value).customMethod()
```

### 13.2 Custom Iteratee

```
_.iteratee = function(value) {
  // Custom iteratee resolution
  return customResolve(value);
};
```

### 13.3 Custom Cache

```
_.memoize.Cache = CustomCache;
// CustomCache must implement get, set, has, delete, clear
```

### 13.4 runInContext

```
var custom = _.runInContext({
  // Custom context properties
  Array: CustomArray,
  Object: CustomObject
});
// Returns new lodash instance using custom context
```

## 14. FP Variant Architecture

### 14.1 Conversion Process

```
For each method:
  1. Fix arity (cap arguments)
  2. Rearrange arguments (iteratee-first, data-last)
  3. Auto-curry
  4. Make immutable (wrap mutating methods)
```

### 14.2 FP Mappings

```
aryMethod: {
  '1': ['castArray', 'ceil', 'create', ...],  // 1-argument methods
  '2': ['add', 'after', 'ary', ...],          // 2-argument methods
  '3': ['assignInWith', 'clamp', ...],        // 3-argument methods
  '4': ['fill', 'setWith', ...]               // 4-argument methods
}

methodRearg: {
  'assignWith': [1, 2, 0],      // Argument reorder mapping
  'differenceBy': [1, 2, 0],
  ...
}

mutate: {
  'array': ['fill', 'pull', ...],   // Array-mutating methods
  'object': ['assign', 'merge', ...]  // Object-mutating methods
}
```

### 14.3 Placeholder Support

```
var _ = require('lodash/fp');
var greet = _.replace(_.__, '!', 'Hello, World');
greet('World');  // 'Hello, !'
```

## 15. Error Handling Strategy

### 15.1 Graceful Degradation

Most functions handle invalid input gracefully:
```
_.map(null, fn)     → []
_.get(null, 'path') → undefined
_.keys(123)         → []
```

### 15.2 Explicit Errors

Errors thrown only for:
- Non-function passed to function utilities
- Invalid template syntax
- Invalid template variable names

### 15.3 Error Types

| Situation | Error Type |
|-----------|------------|
| Non-function argument | TypeError |
| Invalid template | Error |
| Core-js conflict | Error |
