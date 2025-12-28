# Requirements Register

This document contains all numbered requirements extracted from the CSP. Each requirement has a unique ID for traceability.

## Table of Contents

1. [Module Export Requirements](#1-module-export-requirements)
2. [Core API Structure Requirements](#2-core-api-structure-requirements)
3. [Chaining API Requirements](#3-chaining-api-requirements)
4. [Iteratee Shorthand Requirements](#4-iteratee-shorthand-requirements)
5. [Template System Requirements](#5-template-system-requirements)
6. [Array Function Requirements](#6-array-function-requirements)
7. [Collection Function Requirements](#7-collection-function-requirements)
8. [Function Function Requirements](#8-function-function-requirements)
9. [Lang Function Requirements](#9-lang-function-requirements)
10. [Math Function Requirements](#10-math-function-requirements)
11. [Number Function Requirements](#11-number-function-requirements)
12. [Object Function Requirements](#12-object-function-requirements)
13. [String Function Requirements](#13-string-function-requirements)
14. [Util Function Requirements](#14-util-function-requirements)
15. [Behavioral Contract Requirements](#15-behavioral-contract-requirements)
16. [Performance Requirements](#16-performance-requirements)
17. [Security Requirements](#17-security-requirements)
18. [Testing Requirements](#18-testing-requirements)
19. [FP Variant Requirements](#19-fp-variant-requirements)

---

## 1. Module Export Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-MOD-001 | SPECIFICATION.md §2.1.1 | Library SHALL export as global `_` when loaded via script tag | `window._` or `global._` is accessible after loading |
| REQ-MOD-002 | SPECIFICATION.md §2.1.2 | Library SHALL support AMD module format | Can be loaded via RequireJS/Dojo |
| REQ-MOD-003 | SPECIFICATION.md §2.1.3 | Library SHALL support CommonJS module format | Can be required via `require('library')` |
| REQ-MOD-004 | SPECIFICATION.md §2.1.4 | Library SHALL support ES Module format | Can be imported via `import _ from 'library'` |
| REQ-MOD-005 | SPECIFICATION.md §2.1 | Library SHALL use UMD wrapper for combined support | Single build works in browser, Node, and AMD |
| REQ-MOD-006 | SPECIFICATION.md §2.6.2 | Library SHALL provide `noConflict()` method | Returns library reference and restores previous `_` |
| REQ-MOD-007 | SPECIFICATION.md §2.6.3 | Library SHALL provide `runInContext()` method | Returns new library instance with given context |

---

## 2. Core API Structure Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-API-001 | SPECIFICATION.md §2.2 | Library SHALL expose functions directly on main export | `_.functionName(args)` callable |
| REQ-API-002 | SPECIFICATION.md §2.2 | Library SHALL expose `VERSION` property | `_.VERSION` returns semantic version string |
| REQ-API-003 | SPECIFICATION.md §2.2 | Library SHALL expose `templateSettings` property | `_.templateSettings` is configurable object |
| REQ-API-004 | API_REFERENCE.md | Library SHALL implement all 300+ documented functions | All functions in API_REFERENCE.md exist |
| REQ-API-005 | SPECIFICATION.md §2.7 | Library SHALL organize functions into documented categories | Functions grouped by Array, Collection, Function, Lang, Math, Number, Object, Seq, String, Util, Date |

---

## 3. Chaining API Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-CHN-001 | SPECIFICATION.md §2.3.1 | Library SHALL support implicit chaining via `_(value)` | `_(array).map(fn)` works |
| REQ-CHN-002 | SPECIFICATION.md §2.3.2 | Library SHALL support explicit chaining via `_.chain(value)` | `_.chain(array).map(fn).value()` works |
| REQ-CHN-003 | SPECIFICATION.md §2.3.1 | Implicit chains SHALL auto-unwrap single values | Methods returning primitives return unwrapped |
| REQ-CHN-004 | SPECIFICATION.md §2.3.2 | Explicit chains SHALL require `.value()` to unwrap | All chained operations return wrapper until `.value()` |
| REQ-CHN-005 | SPECIFICATION.md §2.3.3 | Chained sequences SHALL support lazy evaluation | Compatible chains defer computation |
| REQ-CHN-006 | ARCHITECTURE.md §5.3 | Lazy chains SHALL fuse compatible operations | map+filter+take executes in single pass |
| REQ-CHN-007 | API_REFERENCE.md | Wrapper SHALL expose `value()` method | Extracts unwrapped value from wrapper |
| REQ-CHN-008 | API_REFERENCE.md | Wrapper SHALL expose `chain()` method | Enables explicit chaining on wrapper |
| REQ-CHN-009 | API_REFERENCE.md | Wrapper SHALL expose `tap()` method | Allows side effects in chain |
| REQ-CHN-010 | API_REFERENCE.md | Wrapper SHALL expose `thru()` method | Allows value transformation in chain |

---

## 4. Iteratee Shorthand Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-ITR-001 | SPECIFICATION.md §A | Property shorthand SHALL convert string to property accessor | `_.map(users, 'name')` returns names |
| REQ-ITR-002 | SPECIFICATION.md §A | Path shorthand SHALL support dot notation | `_.map(users, 'a.b.c')` accesses nested property |
| REQ-ITR-003 | SPECIFICATION.md §A | Matches shorthand SHALL convert object to partial matcher | `_.filter(users, {active:true})` matches objects |
| REQ-ITR-004 | SPECIFICATION.md §A | MatchesProperty shorthand SHALL convert array to path-value matcher | `_.filter(users, ['name','John'])` matches property |
| REQ-ITR-005 | SPECIFICATION.md §A | Identity function SHALL be default iteratee | Omitting iteratee uses identity |

---

## 5. Template System Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-TPL-001 | SPECIFICATION.md §2.5 | `_.template(string)` SHALL return compiled function | Returns function that accepts data object |
| REQ-TPL-002 | SPECIFICATION.md §2.5.1 | `<%= %>` SHALL interpolate raw values | `<%= name %>` outputs value of name |
| REQ-TPL-003 | SPECIFICATION.md §2.5.1 | `<%- %>` SHALL interpolate HTML-escaped values | `<%- html %>` escapes &, <, >, ", ' |
| REQ-TPL-004 | SPECIFICATION.md §2.5.1 | `<% %>` SHALL evaluate JavaScript code | `<% if(x) { %>yes<% } %>` executes conditionally |
| REQ-TPL-005 | SPECIFICATION.md §2.5.2 | Template settings SHALL be configurable | `_.templateSettings` properties modifiable |
| REQ-TPL-006 | SPECIFICATION.md §2.5.2 | Custom delimiters SHALL be supported | Can change interpolate/escape/evaluate patterns |
| REQ-TPL-007 | SPECIFICATION.md §7.3 | Template SHALL validate variable names | Forbidden characters cause error |
| REQ-TPL-008 | SPECIFICATION.md §7.3 | HTML escape SHALL handle &, <, >, ", ' | All five characters properly escaped |

---

## 6. Array Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-ARR-001 | API_REFERENCE.md | `chunk(array, size)` SHALL split array into groups | `chunk([1,2,3,4], 2)` → `[[1,2],[3,4]]` |
| REQ-ARR-002 | API_REFERENCE.md | `compact(array)` SHALL remove falsey values | `compact([0,1,false,2])` → `[1,2]` |
| REQ-ARR-003 | API_REFERENCE.md | `concat(array, ...values)` SHALL concatenate arrays | Flattens one level |
| REQ-ARR-004 | API_REFERENCE.md | `difference(array, ...values)` SHALL exclude values | SameValueZero comparison |
| REQ-ARR-005 | API_REFERENCE.md | `drop(array, n)` SHALL remove n elements from start | Default n=1 |
| REQ-ARR-006 | API_REFERENCE.md | `dropRight(array, n)` SHALL remove n elements from end | Default n=1 |
| REQ-ARR-007 | API_REFERENCE.md | `fill(array, value, start, end)` SHALL fill array | Mutates original array |
| REQ-ARR-008 | API_REFERENCE.md | `findIndex(array, predicate)` SHALL return matching index | Returns -1 if not found |
| REQ-ARR-009 | API_REFERENCE.md | `flatten(array)` SHALL flatten one level | Nested arrays remain |
| REQ-ARR-010 | API_REFERENCE.md | `flattenDeep(array)` SHALL recursively flatten | All nesting removed |
| REQ-ARR-011 | API_REFERENCE.md | `head(array)` SHALL return first element | undefined for empty |
| REQ-ARR-012 | API_REFERENCE.md | `indexOf(array, value)` SHALL find value index | Uses SameValueZero, finds NaN |
| REQ-ARR-013 | API_REFERENCE.md | `intersection(...arrays)` SHALL find common values | Values in all arrays |
| REQ-ARR-014 | API_REFERENCE.md | `last(array)` SHALL return last element | undefined for empty |
| REQ-ARR-015 | API_REFERENCE.md | `pull(array, ...values)` SHALL remove values | Mutates original array |
| REQ-ARR-016 | API_REFERENCE.md | `remove(array, predicate)` SHALL remove matching | Mutates, returns removed |
| REQ-ARR-017 | API_REFERENCE.md | `reverse(array)` SHALL reverse in place | Mutates original array |
| REQ-ARR-018 | API_REFERENCE.md | `slice(array, start, end)` SHALL extract portion | Does not mutate |
| REQ-ARR-019 | API_REFERENCE.md | `sortedIndex(array, value)` SHALL binary search | For sorted arrays |
| REQ-ARR-020 | API_REFERENCE.md | `take(array, n)` SHALL take n from start | Default n=1 |
| REQ-ARR-021 | API_REFERENCE.md | `union(...arrays)` SHALL combine unique values | Preserves first occurrence |
| REQ-ARR-022 | API_REFERENCE.md | `uniq(array)` SHALL remove duplicates | Preserves first occurrence |
| REQ-ARR-023 | API_REFERENCE.md | `without(array, ...values)` SHALL exclude values | Does not mutate |
| REQ-ARR-024 | API_REFERENCE.md | `xor(...arrays)` SHALL return symmetric difference | Values in odd number of arrays |
| REQ-ARR-025 | API_REFERENCE.md | `zip(...arrays)` SHALL group by index | Creates tuples |
| REQ-ARR-026 | API_REFERENCE.md | `unzip(array)` SHALL reverse zip | Ungroups tuples |
| REQ-ARR-027 | API_REFERENCE.md | `zipObject(keys, values)` SHALL create object | Keys paired with values |

---

## 7. Collection Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-COL-001 | API_REFERENCE.md | `forEach(collection, iteratee)` SHALL iterate all | Returns original collection |
| REQ-COL-002 | API_REFERENCE.md | `forEach` SHALL support early exit via `return false` | Iteration stops on false |
| REQ-COL-003 | API_REFERENCE.md | `map(collection, iteratee)` SHALL transform all | Returns new array |
| REQ-COL-004 | API_REFERENCE.md | `filter(collection, predicate)` SHALL select matching | Returns array of matches |
| REQ-COL-005 | API_REFERENCE.md | `reduce(collection, iteratee, accumulator)` SHALL aggregate | Left-to-right |
| REQ-COL-006 | API_REFERENCE.md | `find(collection, predicate)` SHALL return first match | undefined if none |
| REQ-COL-007 | API_REFERENCE.md | `every(collection, predicate)` SHALL test all | true if all pass |
| REQ-COL-008 | API_REFERENCE.md | `some(collection, predicate)` SHALL test any | true if any passes |
| REQ-COL-009 | API_REFERENCE.md | `groupBy(collection, iteratee)` SHALL group by key | Object with arrays |
| REQ-COL-010 | API_REFERENCE.md | `sortBy(collection, iteratees)` SHALL sort | Stable sort |
| REQ-COL-011 | API_REFERENCE.md | `orderBy(collection, iteratees, orders)` SHALL sort with direction | 'asc' or 'desc' |
| REQ-COL-012 | API_REFERENCE.md | `includes(collection, value)` SHALL check membership | SameValueZero |
| REQ-COL-013 | API_REFERENCE.md | `size(collection)` SHALL return count | Works on arrays, objects, strings |
| REQ-COL-014 | API_REFERENCE.md | `sample(collection)` SHALL return random element | Single random element |
| REQ-COL-015 | API_REFERENCE.md | `shuffle(collection)` SHALL randomize order | Fisher-Yates shuffle |

---

## 8. Function Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-FUN-001 | API_REFERENCE.md | `debounce(func, wait, options)` SHALL delay invocation | Delays until wait ms after last call |
| REQ-FUN-002 | API_REFERENCE.md | `debounce` SHALL support `leading` option | Invoke on leading edge |
| REQ-FUN-003 | API_REFERENCE.md | `debounce` SHALL support `trailing` option | Invoke on trailing edge |
| REQ-FUN-004 | API_REFERENCE.md | `debounce` SHALL support `maxWait` option | Maximum delay time |
| REQ-FUN-005 | API_REFERENCE.md | `debounce` SHALL expose `cancel()` method | Cancels pending invocation |
| REQ-FUN-006 | API_REFERENCE.md | `debounce` SHALL expose `flush()` method | Immediately invokes pending |
| REQ-FUN-007 | API_REFERENCE.md | `throttle(func, wait, options)` SHALL limit rate | At most once per wait ms |
| REQ-FUN-008 | API_REFERENCE.md | `memoize(func, resolver)` SHALL cache results | Returns cached value for same args |
| REQ-FUN-009 | API_REFERENCE.md | `memoize.Cache` SHALL be configurable | Custom cache implementation |
| REQ-FUN-010 | API_REFERENCE.md | `curry(func, arity)` SHALL curry function | Returns curried function |
| REQ-FUN-011 | API_REFERENCE.md | `curry` SHALL support placeholder | `_` for partial application |
| REQ-FUN-012 | API_REFERENCE.md | `partial(func, ...partials)` SHALL pre-fill args | Left-to-right |
| REQ-FUN-013 | API_REFERENCE.md | `bind(func, thisArg, ...partials)` SHALL bind context | this binding preserved |
| REQ-FUN-014 | API_REFERENCE.md | `once(func)` SHALL invoke only once | Subsequent calls return first result |
| REQ-FUN-015 | API_REFERENCE.md | `after(n, func)` SHALL invoke after n calls | First n-1 calls do nothing |
| REQ-FUN-016 | API_REFERENCE.md | `before(n, func)` SHALL invoke until n calls | Calls >= n return last result |
| REQ-FUN-017 | API_REFERENCE.md | `defer(func, ...args)` SHALL defer to next tick | Uses setTimeout(..., 0) |
| REQ-FUN-018 | API_REFERENCE.md | `delay(func, wait, ...args)` SHALL delay invocation | Uses setTimeout(..., wait) |
| REQ-FUN-019 | API_REFERENCE.md | `negate(predicate)` SHALL negate result | Returns !predicate() |
| REQ-FUN-020 | API_REFERENCE.md | `flip(func)` SHALL reverse arguments | First becomes last |

---

## 9. Lang Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-LNG-001 | API_REFERENCE.md | `clone(value)` SHALL shallow clone | Own enumerable properties |
| REQ-LNG-002 | API_REFERENCE.md | `cloneDeep(value)` SHALL deep clone | Recursive cloning |
| REQ-LNG-003 | API_REFERENCE.md | Clone SHALL handle circular references | No infinite loop |
| REQ-LNG-004 | API_REFERENCE.md | `isEqual(a, b)` SHALL deep compare | true if equivalent |
| REQ-LNG-005 | API_REFERENCE.md | `isEqual` SHALL handle circular references | No infinite loop |
| REQ-LNG-006 | API_REFERENCE.md | `eq(a, b)` SHALL use SameValueZero | NaN === NaN, +0 === -0 |
| REQ-LNG-007 | API_REFERENCE.md | `isArray(value)` SHALL detect arrays | true for arrays only |
| REQ-LNG-008 | API_REFERENCE.md | `isObject(value)` SHALL detect objects | true for non-null objects |
| REQ-LNG-009 | API_REFERENCE.md | `isFunction(value)` SHALL detect functions | true for functions |
| REQ-LNG-010 | API_REFERENCE.md | `isString(value)` SHALL detect strings | true for strings |
| REQ-LNG-011 | API_REFERENCE.md | `isNumber(value)` SHALL detect numbers | true for numbers |
| REQ-LNG-012 | API_REFERENCE.md | `isBoolean(value)` SHALL detect booleans | true for booleans |
| REQ-LNG-013 | API_REFERENCE.md | `isNaN(value)` SHALL detect NaN | Only true for NaN |
| REQ-LNG-014 | API_REFERENCE.md | `isNil(value)` SHALL detect null/undefined | true for null or undefined |
| REQ-LNG-015 | API_REFERENCE.md | `isEmpty(value)` SHALL detect empty | Empty arrays, objects, strings |
| REQ-LNG-016 | API_REFERENCE.md | `isPlainObject(value)` SHALL detect plain objects | Created by {} or Object constructor |
| REQ-LNG-017 | API_REFERENCE.md | `toArray(value)` SHALL convert to array | Strings to char arrays |
| REQ-LNG-018 | API_REFERENCE.md | `toString(value)` SHALL convert to string | null/undefined → '' |
| REQ-LNG-019 | API_REFERENCE.md | `toNumber(value)` SHALL convert to number | Handles various formats |
| REQ-LNG-020 | API_REFERENCE.md | `toInteger(value)` SHALL convert to integer | Truncates decimals |

---

## 10. Math Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-MTH-001 | API_REFERENCE.md | `add(a, b)` SHALL add numbers | Returns a + b |
| REQ-MTH-002 | API_REFERENCE.md | `subtract(a, b)` SHALL subtract numbers | Returns a - b |
| REQ-MTH-003 | API_REFERENCE.md | `multiply(a, b)` SHALL multiply numbers | Returns a * b |
| REQ-MTH-004 | API_REFERENCE.md | `divide(a, b)` SHALL divide numbers | Returns a / b |
| REQ-MTH-005 | API_REFERENCE.md | `sum(array)` SHALL sum array | Returns total |
| REQ-MTH-006 | API_REFERENCE.md | `mean(array)` SHALL compute average | Returns sum/length |
| REQ-MTH-007 | API_REFERENCE.md | `max(array)` SHALL find maximum | undefined for empty |
| REQ-MTH-008 | API_REFERENCE.md | `min(array)` SHALL find minimum | undefined for empty |
| REQ-MTH-009 | API_REFERENCE.md | `ceil(n, precision)` SHALL round up | To specified precision |
| REQ-MTH-010 | API_REFERENCE.md | `floor(n, precision)` SHALL round down | To specified precision |
| REQ-MTH-011 | API_REFERENCE.md | `round(n, precision)` SHALL round | To nearest at precision |

---

## 11. Number Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-NUM-001 | API_REFERENCE.md | `clamp(number, lower, upper)` SHALL constrain | Returns bounded value |
| REQ-NUM-002 | API_REFERENCE.md | `inRange(n, start, end)` SHALL check range | true if n in [start, end) |
| REQ-NUM-003 | API_REFERENCE.md | `random(lower, upper, floating)` SHALL generate random | Inclusive bounds |

---

## 12. Object Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-OBJ-001 | API_REFERENCE.md | `assign(object, ...sources)` SHALL copy properties | Mutates object |
| REQ-OBJ-002 | API_REFERENCE.md | `defaults(object, ...sources)` SHALL fill undefined | Does not overwrite defined |
| REQ-OBJ-003 | API_REFERENCE.md | `get(object, path, default)` SHALL access property | Supports dot notation |
| REQ-OBJ-004 | API_REFERENCE.md | `set(object, path, value)` SHALL set property | Creates path if needed, mutates |
| REQ-OBJ-005 | API_REFERENCE.md | `has(object, path)` SHALL check existence | true if own property |
| REQ-OBJ-006 | API_REFERENCE.md | `keys(object)` SHALL return own keys | Own enumerable string keys |
| REQ-OBJ-007 | API_REFERENCE.md | `values(object)` SHALL return own values | Own enumerable values |
| REQ-OBJ-008 | API_REFERENCE.md | `pick(object, ...paths)` SHALL select properties | Returns new object |
| REQ-OBJ-009 | API_REFERENCE.md | `omit(object, ...paths)` SHALL exclude properties | Returns new object |
| REQ-OBJ-010 | API_REFERENCE.md | `merge(object, ...sources)` SHALL deep merge | Mutates object |
| REQ-OBJ-011 | API_REFERENCE.md | `invert(object)` SHALL swap keys/values | Returns inverted object |
| REQ-OBJ-012 | API_REFERENCE.md | `mapKeys(object, iteratee)` SHALL transform keys | Returns new object |
| REQ-OBJ-013 | API_REFERENCE.md | `mapValues(object, iteratee)` SHALL transform values | Returns new object |
| REQ-OBJ-014 | API_REFERENCE.md | `toPairs(object)` SHALL convert to entries | Array of [key, value] |
| REQ-OBJ-015 | API_REFERENCE.md | `fromPairs(pairs)` SHALL create from entries | Object from [key, value] |

---

## 13. String Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-STR-001 | API_REFERENCE.md | `camelCase(string)` SHALL convert case | 'hello world' → 'helloWorld' |
| REQ-STR-002 | API_REFERENCE.md | `kebabCase(string)` SHALL convert case | 'hello world' → 'hello-world' |
| REQ-STR-003 | API_REFERENCE.md | `snakeCase(string)` SHALL convert case | 'hello world' → 'hello_world' |
| REQ-STR-004 | API_REFERENCE.md | `capitalize(string)` SHALL capitalize first | 'hello' → 'Hello' |
| REQ-STR-005 | API_REFERENCE.md | `trim(string, chars)` SHALL trim | Removes whitespace or chars |
| REQ-STR-006 | API_REFERENCE.md | `pad(string, length, chars)` SHALL pad both sides | Centers string |
| REQ-STR-007 | API_REFERENCE.md | `repeat(string, n)` SHALL repeat string | Returns repeated string |
| REQ-STR-008 | API_REFERENCE.md | `escape(string)` SHALL HTML escape | Escapes &, <, >, ", ' |
| REQ-STR-009 | API_REFERENCE.md | `unescape(string)` SHALL HTML unescape | Reverses escape |
| REQ-STR-010 | API_REFERENCE.md | `truncate(string, options)` SHALL truncate | Adds omission string |
| REQ-STR-011 | API_REFERENCE.md | `words(string)` SHALL split into words | Returns word array |
| REQ-STR-012 | API_REFERENCE.md | `deburr(string)` SHALL remove diacritics | Latin letters simplified |
| REQ-STR-013 | API_REFERENCE.md | `startsWith(string, target)` SHALL check prefix | true if starts with target |
| REQ-STR-014 | API_REFERENCE.md | `endsWith(string, target)` SHALL check suffix | true if ends with target |

---

## 14. Util Function Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-UTL-001 | API_REFERENCE.md | `identity(value)` SHALL return value | Returns first argument |
| REQ-UTL-002 | API_REFERENCE.md | `noop()` SHALL do nothing | Returns undefined |
| REQ-UTL-003 | API_REFERENCE.md | `constant(value)` SHALL return constant function | Returns function that returns value |
| REQ-UTL-004 | API_REFERENCE.md | `times(n, iteratee)` SHALL iterate n times | Calls iteratee n times |
| REQ-UTL-005 | API_REFERENCE.md | `range(start, end, step)` SHALL generate range | Array of numbers |
| REQ-UTL-006 | API_REFERENCE.md | `uniqueId(prefix)` SHALL generate unique ID | Incrementing ID |
| REQ-UTL-007 | API_REFERENCE.md | `flow(...funcs)` SHALL compose left-to-right | First func called first |
| REQ-UTL-008 | API_REFERENCE.md | `flowRight(...funcs)` SHALL compose right-to-left | Last func called first |
| REQ-UTL-009 | API_REFERENCE.md | `property(path)` SHALL create accessor | Returns value at path |
| REQ-UTL-010 | API_REFERENCE.md | `matches(source)` SHALL create matcher | Partial deep comparison |
| REQ-UTL-011 | API_REFERENCE.md | `attempt(func, ...args)` SHALL try/catch | Returns result or Error |
| REQ-UTL-012 | API_REFERENCE.md | `cond(pairs)` SHALL create conditional | First truthy predicate wins |
| REQ-UTL-013 | API_REFERENCE.md | `mixin(source, options)` SHALL extend library | Adds methods to _ and prototype |
| REQ-UTL-014 | API_REFERENCE.md | `toPath(value)` SHALL parse path string | Returns path array |

---

## 15. Behavioral Contract Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-BHV-001 | SPECIFICATION.md §3.1.1 | Functions SHALL accept null gracefully | No error thrown for null |
| REQ-BHV-002 | SPECIFICATION.md §3.1.1 | Functions SHALL accept undefined gracefully | No error thrown for undefined |
| REQ-BHV-003 | SPECIFICATION.md §3.3.2 | Library SHALL use SameValueZero equality | NaN === NaN, +0 === -0 |
| REQ-BHV-004 | SPECIFICATION.md §3.3.3 | Array iteration SHALL follow index order | 0 to length-1 |
| REQ-BHV-005 | SPECIFICATION.md §3.3.4 | Non-mutating methods SHALL not modify inputs | Input unchanged after call |
| REQ-BHV-006 | SPECIFICATION.md §3.5.1 | null/undefined inputs SHALL return empty/undefined | `_.map(null, fn)` → `[]` |
| REQ-BHV-007 | SPECIFICATION.md §3.5.2 | `isNaN` SHALL only return true for NaN | Not for undefined |
| REQ-BHV-008 | SPECIFICATION.md §3.5.4 | Empty collection iteration SHALL return empty | `_.map([], fn)` → `[]` |
| REQ-BHV-009 | SPECIFICATION.md §3.5.6 | Circular references SHALL be handled | No infinite loop in clone/isEqual |
| REQ-BHV-010 | SPECIFICATION.md §3.4.1 | Non-function to function utils SHALL throw TypeError | `_.curry(123)` throws |

---

## 16. Performance Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-PRF-001 | SPECIFICATION.md §5.1 | Array iteration SHALL be O(n) | Linear time complexity |
| REQ-PRF-002 | SPECIFICATION.md §5.1 | Sorting SHALL be O(n log n) | Standard sort complexity |
| REQ-PRF-003 | SPECIFICATION.md §5.1 | Set operations SHALL use hash optimization for large arrays | O(n+m) for >200 elements |
| REQ-PRF-004 | SPECIFICATION.md §5.3 | Large array threshold SHALL be 200 | Hash optimization at 200+ |
| REQ-PRF-005 | SPECIFICATION.md §5.3 | Default memoize cache limit SHALL be 500 | Max 500 entries |
| REQ-PRF-006 | ARCHITECTURE.md §5.3 | Lazy chains SHALL fuse operations | Single-pass execution |

---

## 17. Security Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-SEC-001 | SPECIFICATION.md §7.1 | Library SHALL validate property paths | `__proto__` handled safely |
| REQ-SEC-002 | SPECIFICATION.md §7.2 | Library SHALL prevent prototype pollution | Cannot pollute Object.prototype via set/merge |
| REQ-SEC-003 | SPECIFICATION.md §7.3 | Template SHALL escape HTML entities | &, <, >, ", ' escaped |
| REQ-SEC-004 | SPECIFICATION.md §7.3 | Template SHALL validate variable names | Forbidden chars rejected |
| REQ-SEC-005 | SPECIFICATION.md §7.3 | Forbidden template chars SHALL include `()=,{}[]/\s` | Error on these characters |

---

## 18. Testing Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-TST-001 | SPECIFICATION.md §8.1.1 | Each function SHALL have unit tests | All functions tested |
| REQ-TST-002 | SPECIFICATION.md §8.1.1 | Tests SHALL cover normal inputs | Happy path tested |
| REQ-TST-003 | SPECIFICATION.md §8.1.1 | Tests SHALL cover null/undefined | Edge cases tested |
| REQ-TST-004 | SPECIFICATION.md §8.1.2 | Tests SHALL cover sparse arrays | Empty slots tested |
| REQ-TST-005 | SPECIFICATION.md §8.1.2 | Tests SHALL cover circular references | Circular objects tested |
| REQ-TST-006 | SPECIFICATION.md §8.1.2 | Tests SHALL cover Unicode strings | Emoji, combining marks tested |
| REQ-TST-007 | SPECIFICATION.md §8.1.3 | Tests SHALL cover chaining | Method chains tested |
| REQ-TST-008 | SPECIFICATION.md §8.1.3 | Tests SHALL cover module formats | UMD, CJS, ESM tested |
| REQ-TST-009 | SPECIFICATION.md §8.3 | Statement coverage SHALL exceed 90% | 90%+ coverage |
| REQ-TST-010 | SPECIFICATION.md §8.3 | Branch coverage SHALL exceed 85% | 85%+ coverage |

---

## 19. FP Variant Requirements

| ID | Source | Requirement | Acceptance Criteria |
|----|--------|-------------|---------------------|
| REQ-FP-001 | SPECIFICATION.md §2.4 | FP methods SHALL have fixed arity | Consistent argument count |
| REQ-FP-002 | SPECIFICATION.md §2.4 | FP methods SHALL be iteratee-first | Data as last argument |
| REQ-FP-003 | SPECIFICATION.md §2.4 | FP methods SHALL be auto-curried | Partial application by default |
| REQ-FP-004 | SPECIFICATION.md §2.4 | FP methods SHALL be immutable | No mutation of inputs |
| REQ-FP-005 | SPECIFICATION.md §2.4 | FP variant SHALL support placeholder | `_.fp.__` or `_.fp.placeholder` |
| REQ-FP-006 | ARCHITECTURE.md §14.2 | FP mappings SHALL specify arity | aryMethod mappings defined |
| REQ-FP-007 | ARCHITECTURE.md §14.2 | FP mappings SHALL specify reorder | methodRearg mappings defined |
| REQ-FP-008 | ARCHITECTURE.md §14.2 | Mutating methods SHALL be wrapped | fill, pull, etc. made immutable |

---

## Summary Statistics

| Category | Count |
|----------|-------|
| Module Export | 7 |
| Core API | 5 |
| Chaining | 10 |
| Iteratee | 5 |
| Template | 8 |
| Array | 27 |
| Collection | 15 |
| Function | 20 |
| Lang | 20 |
| Math | 11 |
| Number | 3 |
| Object | 15 |
| String | 14 |
| Util | 14 |
| Behavioral | 10 |
| Performance | 6 |
| Security | 5 |
| Testing | 10 |
| FP Variant | 8 |
| **Total** | **203** |

---

## Traceability Matrix

All requirements trace to the following source documents:
- SPECIFICATION.md - Main behavioral specification
- API_REFERENCE.md - Function-level specifications
- ARCHITECTURE.md - System design requirements

Each requirement can be verified through:
1. Code review against acceptance criteria
2. Unit tests for functional requirements
3. Integration tests for cross-cutting requirements
4. Performance tests for efficiency requirements
5. Security tests for safety requirements
