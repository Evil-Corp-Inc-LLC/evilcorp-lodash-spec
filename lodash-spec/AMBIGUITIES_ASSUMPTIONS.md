# Ambiguities and Assumptions

This document catalogs ambiguities discovered during specification analysis and the assumptions made to resolve them.

## Table of Contents

1. [Type System Ambiguities](#1-type-system-ambiguities)
2. [Iteration Behavior Ambiguities](#2-iteration-behavior-ambiguities)
3. [Edge Case Handling Ambiguities](#3-edge-case-handling-ambiguities)
4. [Performance Characteristic Ambiguities](#4-performance-characteristic-ambiguities)
5. [Configuration Ambiguities](#5-configuration-ambiguities)
6. [Chaining Behavior Ambiguities](#6-chaining-behavior-ambiguities)
7. [FP Variant Ambiguities](#7-fp-variant-ambiguities)
8. [Template System Ambiguities](#8-template-system-ambiguities)
9. [Security Boundary Ambiguities](#9-security-boundary-ambiguities)
10. [Cross-Environment Ambiguities](#10-cross-environment-ambiguities)

---

## 1. Type System Ambiguities

### AMB-001: isArrayLike Threshold

**Ambiguity**: The exact definition of "valid array-like length" is implementation-dependent.

**Missing Detail**: Upper bound for length property.

**Assumption (ASM-001)**: Length must be non-negative integer not exceeding MAX_SAFE_INTEGER (9007199254740991).

**Impact/Risk**: Low - Standard JavaScript limitation, well-documented.

---

### AMB-002: isPlainObject Cross-Realm Detection

**Ambiguity**: How to detect plain objects from different JavaScript realms (iframes, VMs).

**Missing Detail**: Specific algorithm for cross-realm object detection.

**Assumption (ASM-002)**: Use Object.getPrototypeOf and check against Object.prototype, with fallback for cross-realm objects using constructor.name comparison.

**Impact/Risk**: Medium - Cross-realm objects may not be detected correctly in all edge cases.

---

### AMB-003: isFunction for Async/Generator Functions

**Ambiguity**: Whether `isFunction` returns true for async functions and generator functions.

**Missing Detail**: Explicit list of function types considered "functions".

**Assumption (ASM-003)**: `isFunction` returns true for all callable function types including:
- Regular functions
- Arrow functions
- Async functions
- Generator functions
- Async generator functions
- Bound functions

**Impact/Risk**: Low - Standard expectation matches JavaScript semantics.

---

### AMB-004: Buffer Detection Without Node.js

**Ambiguity**: How `isBuffer` behaves in browser environments without Buffer.

**Missing Detail**: Behavior when Buffer is not defined.

**Assumption (ASM-004)**: `isBuffer` returns false for all values when Buffer is not available. Does not throw errors.

**Impact/Risk**: Low - Graceful degradation is expected behavior.

---

### AMB-005: Typed Array Detection

**Ambiguity**: Complete list of typed array types to support.

**Missing Detail**: Explicit enumeration of typed array types.

**Assumption (ASM-005)**: Support all standard typed arrays:
- Int8Array, Uint8Array, Uint8ClampedArray
- Int16Array, Uint16Array
- Int32Array, Uint32Array
- Float32Array, Float64Array
- BigInt64Array, BigUint64Array (if available)

**Impact/Risk**: Low - Well-defined by ECMAScript.

---

## 2. Iteration Behavior Ambiguities

### AMB-006: Object Iteration Order

**Ambiguity**: Order of keys when iterating over objects.

**Missing Detail**: Whether to guarantee insertion order.

**Assumption (ASM-006)**: Follow ES2015+ specification:
1. Integer indices in ascending numeric order
2. String keys in insertion order
3. Symbol keys in insertion order

**Impact/Risk**: Low - Matches modern JavaScript behavior.

---

### AMB-007: Sparse Array Handling in map/filter

**Ambiguity**: How sparse arrays (with holes) are processed.

**Missing Detail**: Whether holes are skipped or converted to undefined.

**Assumption (ASM-007)**: Holes are converted to `undefined` values. `_.map([1,,3], identity)` returns `[1, undefined, 3]`.

**Impact/Risk**: Medium - Different from native Array.map which skips holes.

---

### AMB-008: forEach Return False Early Exit

**Ambiguity**: Whether returning `false` from iteratee stops iteration for all forEach variants.

**Missing Detail**: Which iteration functions support early exit.

**Assumption (ASM-008)**: Early exit via `return false` is supported by:
- `forEach`, `forEachRight`
- `forIn`, `forInRight`
- `forOwn`, `forOwnRight`
- `every` (naturally exits on false)
- `some` (naturally exits on true)
- `find`, `findLast` (exits on match)

**Impact/Risk**: Low - Well-established behavior.

---

### AMB-009: Inherited Property Iteration

**Ambiguity**: Exact difference between `In` variants and base variants.

**Missing Detail**: Treatment of non-enumerable inherited properties.

**Assumption (ASM-009)**: 
- `forIn`/`keysIn` iterate over own AND inherited enumerable string properties
- `forOwn`/`keys` iterate over only own enumerable string properties
- Non-enumerable properties are never included

**Impact/Risk**: Low - Standard JavaScript enumeration behavior.

---

## 3. Edge Case Handling Ambiguities

### AMB-010: Negative Array Indices

**Ambiguity**: How negative indices are handled in array functions.

**Missing Detail**: Consistent negative index behavior across functions.

**Assumption (ASM-010)**:
- Functions like `nth`, `slice`, `fill`: Negative indices count from end
- `indexOf`, `findIndex`: Negative fromIndex wraps around
- Functions that create indices: No negative indices in output

**Impact/Risk**: Low - Matches common expectations.

---

### AMB-011: NaN as Object Key

**Ambiguity**: Behavior when NaN is used as an object key or in key-based operations.

**Missing Detail**: NaN coercion in property paths.

**Assumption (ASM-011)**: NaN is converted to string "NaN" when used as object key, consistent with JavaScript behavior.

**Impact/Risk**: Low - Standard JavaScript coercion.

---

### AMB-012: Symbol Properties in Clone/Assign

**Ambiguity**: Whether Symbol-keyed properties are included in clone/assign operations.

**Missing Detail**: Explicit handling of Symbol properties.

**Assumption (ASM-012)**: Own enumerable Symbol-keyed properties are included in:
- `clone`, `cloneDeep`
- `assign`, `assignIn`
- `merge`

**Impact/Risk**: Low - Modern JavaScript expectation.

---

### AMB-013: Circular Reference in isEqual

**Ambiguity**: What happens when comparing circular structures that are "equivalent" but different objects.

**Missing Detail**: Definition of equality for circular structures.

**Assumption (ASM-013)**: Two circular structures are equal if:
1. All non-circular properties are deeply equal
2. Circular references point to equivalent positions in the structure

**Impact/Risk**: Medium - Complex edge case, potential for false positives/negatives.

---

### AMB-014: Empty Array reduce Behavior

**Ambiguity**: Behavior of `reduce` on empty array without initial value.

**Missing Detail**: Whether to throw or return undefined.

**Assumption (ASM-014)**: `_.reduce([], fn)` without accumulator returns `undefined` (does not throw).

**Impact/Risk**: Medium - Different from native Array.reduce which throws.

---

### AMB-015: Very Large Numbers in range

**Ambiguity**: Behavior when range would create extremely large arrays.

**Missing Detail**: Maximum range size, memory limits.

**Assumption (ASM-015)**: 
- Range size is limited to MAX_ARRAY_LENGTH (4294967295)
- `range(0, Infinity)` returns array up to MAX_ARRAY_LENGTH
- Very large ranges may cause performance issues but don't throw

**Impact/Risk**: Low - Practical limitation, matches array limits.

---

## 4. Performance Characteristic Ambiguities

### AMB-016: Large Array Optimization Threshold

**Ambiguity**: Exact threshold for switching to hash-based optimization.

**Missing Detail**: Configurable or fixed threshold.

**Assumption (ASM-016)**: Fixed threshold of 200 elements for:
- `difference`, `intersection`, `union`
- `uniq` and variants
- `includes`, `indexOf` (in some cases)

**Impact/Risk**: Low - Performance detail, not behavioral.

---

### AMB-017: Memoize Cache Eviction

**Ambiguity**: What happens when memoize cache exceeds maximum size.

**Missing Detail**: Cache eviction policy.

**Assumption (ASM-017)**: Default memoize.Cache (MapCache) has no automatic eviction. Cache grows unbounded unless explicitly cleared or custom cache with eviction is used.

**Impact/Risk**: Medium - Potential memory leak in long-running applications.

---

### AMB-018: Lazy Evaluation Compatibility

**Ambiguity**: Which chains are compatible with lazy evaluation.

**Missing Detail**: Complete list of lazy-compatible methods.

**Assumption (ASM-018)**: Lazy evaluation applies to chains of:
- `drop`, `dropRight`, `dropWhile`, `dropRightWhile`
- `filter`, `map`, `reject`
- `take`, `takeRight`, `takeWhile`, `takeRightWhile`
- `slice`

Other methods force evaluation.

**Impact/Risk**: Low - Performance optimization detail.

---

## 5. Configuration Ambiguities

### AMB-019: templateSettings Mutation

**Ambiguity**: Whether mutating `templateSettings` affects already-compiled templates.

**Missing Detail**: Template setting snapshot behavior.

**Assumption (ASM-019)**: Template settings are captured at `_.template()` call time. Subsequent mutations to `_.templateSettings` do not affect already-compiled templates.

**Impact/Risk**: Low - Standard closure behavior.

---

### AMB-020: Custom memoize.Cache Requirements

**Ambiguity**: Required interface for custom memoize cache.

**Missing Detail**: Minimum required methods.

**Assumption (ASM-020)**: Custom cache must implement:
- `get(key)` - Retrieve value
- `set(key, value)` - Store value
- `has(key)` - Check existence

Optional:
- `delete(key)` - Remove entry
- `clear()` - Remove all entries

**Impact/Risk**: Low - Standard Map-like interface.

---

## 6. Chaining Behavior Ambiguities

### AMB-021: Implicit Unwrapping Threshold

**Ambiguity**: Which methods automatically unwrap in implicit chains.

**Missing Detail**: Complete list of unwrapping vs. non-unwrapping methods.

**Assumption (ASM-021)**: Methods returning single values unwrap:
- Element access: `head`, `last`, `nth`, `first`
- Search: `find`, `findIndex`, `indexOf`
- Aggregation: `reduce`, `size`, `max`, `min`, `sum`
- Predicates: `every`, `some`, `includes`

Methods returning collections remain wrapped.

**Impact/Risk**: Low - Logical based on return type.

---

### AMB-022: Chain with Mutating Methods

**Ambiguity**: Behavior of mutating methods in chains.

**Missing Detail**: Whether mutations affect original or work on copy.

**Assumption (ASM-022)**: In chains, mutating methods (`fill`, `pull`, `reverse`, etc.) mutate the current value in the chain, not the original input.

For explicit chains, this means:
```javascript
var arr = [1, 2, 3];
_.chain(arr).reverse().value(); // Returns [3, 2, 1], arr is [1, 2, 3]
```

**Impact/Risk**: Medium - Behavioral difference from standalone method calls.

---

## 7. FP Variant Ambiguities

### AMB-023: FP Arity Cap Details

**Ambiguity**: Exact arity for each method in FP variant.

**Missing Detail**: Complete arity mapping.

**Assumption (ASM-023)**: Use documented aryMethod mappings:
- Arity 1: Methods taking single argument (e.g., `castArray`, `invert`)
- Arity 2: Most common (e.g., `map`, `filter`)
- Arity 3: Methods with extra options (e.g., `reduce`, `slice`)
- Arity 4: Few methods (e.g., `fill`)

**Impact/Risk**: Low - Documented in mappings.

---

### AMB-024: FP Placeholder Semantics

**Ambiguity**: Behavior when multiple placeholders are used.

**Missing Detail**: Placeholder filling order.

**Assumption (ASM-024)**: Placeholders are filled left-to-right with arguments:
```javascript
_.fp.slice(_, 3)(1)  // Equivalent to _.fp.slice(1, 3)
_.fp.slice(_, _)(1)(3)  // Same result
```

**Impact/Risk**: Low - Standard placeholder behavior.

---

### AMB-025: FP Immutable Wrapper Details

**Ambiguity**: How immutable wrappers work for mutating methods.

**Missing Detail**: Clone strategy for immutable operations.

**Assumption (ASM-025)**: Mutating methods in FP variant:
1. Shallow clone the input
2. Apply mutation to clone
3. Return cloned result

Does not deep clone unless the method itself is deep (like `cloneDeep`).

**Impact/Risk**: Medium - Shallow vs. deep clone matters for nested structures.

---

## 8. Template System Ambiguities

### AMB-026: Template Error Handling

**Ambiguity**: What errors can template compilation throw.

**Missing Detail**: Error conditions and types.

**Assumption (ASM-026)**: Template throws errors for:
- Invalid variable name (contains forbidden characters)
- Syntax errors in evaluated code
- Reference errors in interpolated expressions

All are standard Error type, not custom types.

**Impact/Risk**: Low - Standard JavaScript errors.

---

### AMB-027: Template print() Behavior

**Ambiguity**: Whether `print()` function is available in templates.

**Missing Detail**: Template context available variables.

**Assumption (ASM-027)**: Templates have access to:
- Data object properties (via `variable` option or `obj` default)
- `print(value)` function for output
- Imports from `imports` option

**Impact/Risk**: Low - Documented feature.

---

### AMB-028: Nested Template Delimiter Handling

**Ambiguity**: How to handle delimiters within strings inside templates.

**Missing Detail**: Delimiter escaping mechanism.

**Assumption (ASM-028)**: Delimiters within JavaScript strings are not processed:
```javascript
_.template('<%= "<%=" %>')  // Outputs "<%="
```

**Impact/Risk**: Low - Standard string handling.

---

## 9. Security Boundary Ambiguities

### AMB-029: Prototype Pollution Paths

**Ambiguity**: Complete list of blocked paths for prototype pollution.

**Missing Detail**: All dangerous property paths.

**Assumption (ASM-029)**: Blocked paths include:
- `__proto__`
- `constructor` when followed by `prototype`
- `prototype` when on Object/Array/Function constructors

Methods affected: `set`, `setWith`, `merge`, `mergeWith`, `defaults`, `defaultsDeep`, `assign`, `assignIn`.

**Impact/Risk**: High - Security critical, may need updates as new vectors discovered.

---

### AMB-030: Template XSS Protection

**Ambiguity**: Exact HTML entities escaped in `<%- %>`.

**Missing Detail**: Complete entity mapping.

**Assumption (ASM-030)**: HTML escape converts:
- `&` → `&amp;`
- `<` → `&lt;`
- `>` → `&gt;`
- `"` → `&quot;`
- `'` → `&#39;`

Does not escape other characters (e.g., `/`, `` ` ``).

**Impact/Risk**: Medium - Standard HTML escaping, may not cover all contexts.

---

## 10. Cross-Environment Ambiguities

### AMB-031: Global Object Detection

**Ambiguity**: Order of global object detection across environments.

**Missing Detail**: Priority when multiple globals available.

**Assumption (ASM-031)**: Detection order:
1. `globalThis` (ES2020+)
2. `self` (browsers, workers)
3. `window` (browsers)
4. `global` (Node.js)
5. `Function('return this')()` (fallback)

**Impact/Risk**: Low - Comprehensive detection handles all environments.

---

### AMB-032: WeakMap/WeakSet Availability

**Ambiguity**: Behavior when WeakMap/WeakSet are not available.

**Missing Detail**: Fallback strategy.

**Assumption (ASM-032)**: 
- `isWeakMap`/`isWeakSet` return false if types not available
- Internal Stack uses fallback to ListCache when WeakMap unavailable
- No feature degradation, just different internal implementation

**Impact/Risk**: Low - Transparent fallback.

---

### AMB-033: Unicode Support Level

**Ambiguity**: Extent of Unicode support in string functions.

**Missing Detail**: Unicode categories supported.

**Assumption (ASM-033)**: String functions support:
- Basic Multilingual Plane (BMP) characters
- Surrogate pairs for characters outside BMP
- Combining diacritical marks (for `deburr`)
- Zero-width joiners (for proper emoji handling)
- Regional indicator symbols (for flag emoji)

**Impact/Risk**: Medium - Full Unicode support is complex.

---

## Summary

| Category | Count | High Risk | Medium Risk | Low Risk |
|----------|-------|-----------|-------------|----------|
| Type System | 5 | 0 | 1 | 4 |
| Iteration | 4 | 0 | 1 | 3 |
| Edge Cases | 6 | 0 | 2 | 4 |
| Performance | 3 | 0 | 1 | 2 |
| Configuration | 2 | 0 | 0 | 2 |
| Chaining | 2 | 0 | 1 | 1 |
| FP Variant | 3 | 0 | 1 | 2 |
| Templates | 3 | 0 | 0 | 3 |
| Security | 2 | 1 | 1 | 0 |
| Environment | 3 | 0 | 1 | 2 |
| **Total** | **33** | **1** | **9** | **23** |

---

## Recommendations

1. **High Risk Items**: Security-related assumptions (AMB-029) should be reviewed by security experts before deployment.

2. **Medium Risk Items**: Test extensively with edge cases; consider documenting behavioral differences from native JavaScript.

3. **Low Risk Items**: Proceed with implementation; assumptions align with common expectations.

4. **Future Clarification**: If implementing from this spec, document any additional ambiguities discovered during development.
