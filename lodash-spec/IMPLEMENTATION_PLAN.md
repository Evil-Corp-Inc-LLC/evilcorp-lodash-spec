# Implementation Plan

This document provides a phased implementation plan for building the utility library from the Clean Room Specification.

## Overview

The implementation is organized into 8 phases:

1. **Phase 1**: Core Infrastructure
2. **Phase 2**: Internal Utilities
3. **Phase 3**: Lang Functions (Type Checking & Conversion)
4. **Phase 4**: Array & Collection Functions
5. **Phase 5**: Object & String Functions
6. **Phase 6**: Function & Util Functions
7. **Phase 7**: Chaining, Template & FP Variant
8. **Phase 8**: Testing, Build & Distribution

---

## Phase 1: Core Infrastructure

**Duration**: 2-3 days
**Requirements Addressed**: REQ-MOD-001 through REQ-MOD-007, REQ-API-001 through REQ-API-003

### Step 1.1: Project Setup

**Tasks**:
1. Initialize project with package.json
2. Set up directory structure:
   ```
   src/
   ├── index.js           # Main entry point
   ├── _internal/         # Internal utilities
   ├── array/             # Array functions
   ├── collection/        # Collection functions
   ├── function/          # Function functions
   ├── lang/              # Lang functions
   ├── math/              # Math functions
   ├── number/            # Number functions
   ├── object/            # Object functions
   ├── seq/               # Seq functions
   ├── string/            # String functions
   └── util/              # Util functions
   ```
3. Set up development tools (linting, testing framework)
4. Configure build system

**Deliverables**:
- Project skeleton with directory structure
- package.json with scripts
- Build configuration (Rollup/Webpack)

### Step 1.2: Module Export System

**Tasks**:
1. Implement UMD wrapper structure
2. Detect module environment (AMD, CommonJS, ES Module, Global)
3. Export library based on environment
4. Implement `noConflict()` function
5. Implement `runInContext()` function

**Deliverables**:
- UMD-compatible module wrapper
- Environment detection logic
- `noConflict` and `runInContext` functions

### Step 1.3: Core Library Object

**Tasks**:
1. Create main library function `lodash(value)`
2. Add `VERSION` property
3. Add `templateSettings` property with defaults
4. Set up function attachment mechanism

**Deliverables**:
- Main library object
- Static properties
- Function registration mechanism

---

## Phase 2: Internal Utilities

**Duration**: 3-4 days
**Requirements Addressed**: REQ-BHV-001 through REQ-BHV-010, REQ-PRF-001 through REQ-PRF-006

### Step 2.1: Type Detection System

**Tasks**:
1. Implement `getTag(value)` using Object.prototype.toString
2. Define type tag constants
3. Implement basic type checks:
   - `isArray`, `isObject`, `isFunction`
   - `isString`, `isNumber`, `isBoolean`
   - `isNull`, `isUndefined`, `isNil`
4. Implement composite checks:
   - `isArrayLike`, `isArrayLikeObject`
   - `isObjectLike`, `isPlainObject`

**Deliverables**:
- Type detection module
- Type tag constants
- Basic type check functions

### Step 2.2: Equality System

**Tasks**:
1. Implement SameValueZero comparison
2. Implement deep equality comparison:
   - Handle primitives
   - Handle arrays
   - Handle plain objects
   - Handle special objects (Date, RegExp, Error)
   - Handle Map, Set
   - Handle circular references
3. Implement partial matching (`isMatch`)

**Deliverables**:
- `baseEq` (SameValueZero)
- `baseIsEqual` (deep equality)
- `baseIsMatch` (partial matching)
- Circular reference tracking (Stack)

### Step 2.3: Clone System

**Tasks**:
1. Implement shallow clone:
   - Clone arrays
   - Clone plain objects
   - Clone buffers and typed arrays
2. Implement deep clone:
   - Recursive cloning
   - Circular reference handling
   - Special object cloning (Date, RegExp, Map, Set)

**Deliverables**:
- `baseClone` (shallow/deep)
- `cloneBuffer`, `cloneTypedArray`
- Circular reference handling

### Step 2.4: Iteratee System

**Tasks**:
1. Implement iteratee resolution:
   - Function passthrough
   - Property shorthand (string)
   - Matches shorthand (object)
   - MatchesProperty shorthand (array)
   - Identity default
2. Implement iteratee arity capping
3. Implement `baseIteratee`

**Deliverables**:
- `baseIteratee` function
- Shorthand resolution logic
- Arity capping

### Step 2.5: Property Path System

**Tasks**:
1. Implement path parsing:
   - Dot notation
   - Bracket notation
   - Quoted keys
2. Implement path operations:
   - `baseGet` (get value at path)
   - `baseSet` (set value at path)
   - `baseHas` (check path existence)
3. Implement path to array conversion

**Deliverables**:
- `stringToPath` parser
- `baseGet`, `baseSet`, `baseHas`
- Path utilities

### Step 2.6: Cache System

**Tasks**:
1. Implement Hash (for string keys)
2. Implement ListCache (array-based fallback)
3. Implement MapCache (Map-based when available)
4. Implement Stack (for tracking seen objects)

**Deliverables**:
- Cache implementations
- Stack for circular reference tracking

---

## Phase 3: Lang Functions

**Duration**: 3-4 days
**Requirements Addressed**: REQ-LNG-001 through REQ-LNG-020

### Step 3.1: Type Checking Functions

**Tasks**:
1. Implement complete type checks:
   - `isArguments`, `isArrayBuffer`, `isBuffer`
   - `isDate`, `isElement`, `isEmpty`
   - `isError`, `isFinite`, `isInteger`
   - `isLength`, `isMap`, `isNaN`
   - `isNative`, `isRegExp`, `isSafeInteger`
   - `isSet`, `isSymbol`, `isTypedArray`
   - `isWeakMap`, `isWeakSet`

**Deliverables**:
- All `is*` functions

### Step 3.2: Comparison Functions

**Tasks**:
1. Implement `eq`, `gt`, `gte`, `lt`, `lte`
2. Implement `isEqual`, `isEqualWith`
3. Implement `isMatch`, `isMatchWith`
4. Implement `conformsTo`

**Deliverables**:
- Comparison functions

### Step 3.3: Conversion Functions

**Tasks**:
1. Implement `toArray`
2. Implement `toFinite`, `toInteger`, `toLength`, `toNumber`, `toSafeInteger`
3. Implement `toString`
4. Implement `toPlainObject`

**Deliverables**:
- Conversion functions

### Step 3.4: Clone Functions

**Tasks**:
1. Implement `clone`, `cloneWith`
2. Implement `cloneDeep`, `cloneDeepWith`
3. Implement `castArray`

**Deliverables**:
- Clone functions

---

## Phase 4: Array & Collection Functions

**Duration**: 5-7 days
**Requirements Addressed**: REQ-ARR-001 through REQ-ARR-027, REQ-COL-001 through REQ-COL-015

### Step 4.1: Basic Array Operations

**Tasks**:
1. Implement element access:
   - `head`/`first`, `last`, `nth`
   - `initial`, `tail`
2. Implement slicing:
   - `slice`, `take`, `takeRight`
   - `drop`, `dropRight`
3. Implement `indexOf`, `lastIndexOf`

**Deliverables**:
- Basic array access functions

### Step 4.2: Array Transformation

**Tasks**:
1. Implement `chunk`, `compact`, `concat`
2. Implement `flatten`, `flattenDeep`, `flattenDepth`
3. Implement `fromPairs`
4. Implement `zip`, `unzip`, `zipObject`, `zipObjectDeep`
5. Implement `reverse`

**Deliverables**:
- Array transformation functions

### Step 4.3: Array Filtering

**Tasks**:
1. Implement `difference`, `differenceBy`, `differenceWith`
2. Implement `intersection`, `intersectionBy`, `intersectionWith`
3. Implement `union`, `unionBy`, `unionWith`
4. Implement `xor`, `xorBy`, `xorWith`
5. Implement `uniq`, `uniqBy`, `uniqWith`
6. Implement `without`

**Deliverables**:
- Set operation functions

### Step 4.4: Array Mutation

**Tasks**:
1. Implement `fill`
2. Implement `pull`, `pullAll`, `pullAllBy`, `pullAllWith`, `pullAt`
3. Implement `remove`

**Deliverables**:
- Mutating array functions

### Step 4.5: Array Search

**Tasks**:
1. Implement `findIndex`, `findLastIndex`
2. Implement `sortedIndex`, `sortedIndexBy`, `sortedIndexOf`
3. Implement `sortedLastIndex`, `sortedLastIndexBy`, `sortedLastIndexOf`
4. Implement `sortedUniq`, `sortedUniqBy`

**Deliverables**:
- Search functions

### Step 4.6: Predicate Array Functions

**Tasks**:
1. Implement `dropWhile`, `dropRightWhile`
2. Implement `takeWhile`, `takeRightWhile`

**Deliverables**:
- Predicate-based array functions

### Step 4.7: Collection Iteration

**Tasks**:
1. Implement `forEach`/`each`, `forEachRight`/`eachRight`
2. Implement `map`
3. Implement `filter`, `reject`
4. Implement `reduce`, `reduceRight`
5. Implement `find`, `findLast`

**Deliverables**:
- Core iteration functions

### Step 4.8: Collection Aggregation

**Tasks**:
1. Implement `every`, `some`
2. Implement `countBy`, `groupBy`, `keyBy`
3. Implement `partition`
4. Implement `sortBy`, `orderBy`

**Deliverables**:
- Aggregation functions

### Step 4.9: Collection Utilities

**Tasks**:
1. Implement `includes`
2. Implement `invokeMap`
3. Implement `flatMap`, `flatMapDeep`, `flatMapDepth`
4. Implement `sample`, `sampleSize`, `shuffle`
5. Implement `size`

**Deliverables**:
- Collection utility functions

---

## Phase 5: Object & String Functions

**Duration**: 4-5 days
**Requirements Addressed**: REQ-OBJ-001 through REQ-OBJ-015, REQ-STR-001 through REQ-STR-014

### Step 5.1: Object Property Access

**Tasks**:
1. Implement `get`, `has`, `hasIn`
2. Implement `set`, `setWith`
3. Implement `unset`
4. Implement `update`, `updateWith`
5. Implement `result`

**Deliverables**:
- Property access functions

### Step 5.2: Object Keys & Values

**Tasks**:
1. Implement `keys`, `keysIn`
2. Implement `values`, `valuesIn`
3. Implement `toPairs`/`entries`, `toPairsIn`/`entriesIn`
4. Implement `fromPairs`

**Deliverables**:
- Key/value functions

### Step 5.3: Object Manipulation

**Tasks**:
1. Implement `assign`, `assignIn`/`extend`, `assignWith`, `assignInWith`
2. Implement `defaults`, `defaultsDeep`
3. Implement `merge`, `mergeWith`
4. Implement `pick`, `pickBy`
5. Implement `omit`, `omitBy`

**Deliverables**:
- Object manipulation functions

### Step 5.4: Object Transformation

**Tasks**:
1. Implement `mapKeys`, `mapValues`
2. Implement `invert`, `invertBy`
3. Implement `transform`
4. Implement `create`

**Deliverables**:
- Object transformation functions

### Step 5.5: Object Iteration

**Tasks**:
1. Implement `forIn`, `forInRight`
2. Implement `forOwn`, `forOwnRight`
3. Implement `findKey`, `findLastKey`
4. Implement `at`

**Deliverables**:
- Object iteration functions

### Step 5.6: Object Utilities

**Tasks**:
1. Implement `functions`, `functionsIn`
2. Implement `invoke`

**Deliverables**:
- Object utility functions

### Step 5.7: String Case Conversion

**Tasks**:
1. Implement word splitting (`words`)
2. Implement `camelCase`, `kebabCase`, `snakeCase`
3. Implement `capitalize`, `lowerCase`, `upperCase`
4. Implement `lowerFirst`, `upperFirst`
5. Implement `startCase`

**Deliverables**:
- Case conversion functions

### Step 5.8: String Manipulation

**Tasks**:
1. Implement `trim`, `trimStart`, `trimEnd`
2. Implement `pad`, `padStart`, `padEnd`
3. Implement `repeat`
4. Implement `replace`, `split`
5. Implement `truncate`

**Deliverables**:
- String manipulation functions

### Step 5.9: String Utilities

**Tasks**:
1. Implement `escape`, `unescape`
2. Implement `escapeRegExp`
3. Implement `deburr`
4. Implement `startsWith`, `endsWith`
5. Implement `toLower`, `toUpper`
6. Implement `parseInt`

**Deliverables**:
- String utility functions

---

## Phase 6: Function & Util Functions

**Duration**: 4-5 days
**Requirements Addressed**: REQ-FUN-001 through REQ-FUN-020, REQ-UTL-001 through REQ-UTL-014, REQ-MTH-001 through REQ-MTH-011, REQ-NUM-001 through REQ-NUM-003

### Step 6.1: Function Wrapping

**Tasks**:
1. Implement `bind`, `bindKey`
2. Implement `partial`, `partialRight`
3. Implement `wrap`

**Deliverables**:
- Binding and partial application

### Step 6.2: Function Currying

**Tasks**:
1. Implement `curry`, `curryRight`
2. Implement placeholder support
3. Implement `ary`, `unary`
4. Implement `rearg`, `flip`

**Deliverables**:
- Currying functions

### Step 6.3: Function Timing

**Tasks**:
1. Implement `debounce` with options (leading, trailing, maxWait)
2. Add `cancel()` and `flush()` methods
3. Implement `throttle` with options
4. Implement `defer`, `delay`

**Deliverables**:
- Timing control functions

### Step 6.4: Function Restriction

**Tasks**:
1. Implement `before`, `after`
2. Implement `once`
3. Implement `memoize` with configurable cache

**Deliverables**:
- Invocation restriction functions

### Step 6.5: Function Utilities

**Tasks**:
1. Implement `negate`
2. Implement `overArgs`
3. Implement `rest`, `spread`

**Deliverables**:
- Function utility functions

### Step 6.6: Util Constants & Identity

**Tasks**:
1. Implement `identity`, `noop`, `constant`
2. Implement `stubArray`, `stubFalse`, `stubObject`, `stubString`, `stubTrue`
3. Implement `defaultTo`

**Deliverables**:
- Constant and stub functions

### Step 6.7: Util Composition

**Tasks**:
1. Implement `flow`, `flowRight`
2. Implement `over`, `overEvery`, `overSome`
3. Implement `cond`

**Deliverables**:
- Function composition

### Step 6.8: Util Accessors

**Tasks**:
1. Implement `property`, `propertyOf`
2. Implement `method`, `methodOf`
3. Implement `matches`, `matchesProperty`
4. Implement `conforms`
5. Implement `nthArg`

**Deliverables**:
- Accessor factory functions

### Step 6.9: Util Miscellaneous

**Tasks**:
1. Implement `range`, `rangeRight`
2. Implement `times`
3. Implement `uniqueId`
4. Implement `toPath`
5. Implement `attempt`
6. Implement `bindAll`
7. Implement `iteratee`

**Deliverables**:
- Miscellaneous utility functions

### Step 6.10: Math Functions

**Tasks**:
1. Implement `add`, `subtract`, `multiply`, `divide`
2. Implement `sum`, `sumBy`
3. Implement `mean`, `meanBy`
4. Implement `max`, `maxBy`, `min`, `minBy`
5. Implement `ceil`, `floor`, `round`

**Deliverables**:
- Math functions

### Step 6.11: Number Functions

**Tasks**:
1. Implement `clamp`
2. Implement `inRange`
3. Implement `random`

**Deliverables**:
- Number functions

### Step 6.12: Date Functions

**Tasks**:
1. Implement `now`

**Deliverables**:
- Date function

---

## Phase 7: Chaining, Template & FP Variant

**Duration**: 5-7 days
**Requirements Addressed**: REQ-CHN-001 through REQ-CHN-010, REQ-TPL-001 through REQ-TPL-008, REQ-FP-001 through REQ-FP-008

### Step 7.1: Base Wrapper

**Tasks**:
1. Implement `BaseLodash` prototype
2. Implement `LodashWrapper` class
3. Add `__wrapped__`, `__actions__`, `__chain__` properties
4. Implement method chaining logic

**Deliverables**:
- Base wrapper classes

### Step 7.2: Wrapper Methods

**Tasks**:
1. Add all chainable methods to prototype
2. Implement implicit unwrapping for single-value returns
3. Implement `value()`, `valueOf()`, `toJSON()`
4. Implement `chain()`, `commit()`, `plant()`

**Deliverables**:
- Complete wrapper method set

### Step 7.3: Lazy Wrapper

**Tasks**:
1. Implement `LazyWrapper` class
2. Add lazy properties (`__iteratees__`, `__takeCount__`, `__views__`)
3. Implement lazy versions of `map`, `filter`, `take`, `drop`
4. Implement shortcut fusion for compatible chains

**Deliverables**:
- Lazy evaluation support

### Step 7.4: Seq Functions

**Tasks**:
1. Implement `chain` function
2. Implement `tap`, `thru`

**Deliverables**:
- Sequence functions

### Step 7.5: Template Compilation

**Tasks**:
1. Implement template source generation
2. Handle interpolate (`<%= %>`) delimiters
3. Handle escape (`<%- %>`) delimiters
4. Handle evaluate (`<% %>`) delimiters
5. Implement HTML entity escaping

**Deliverables**:
- Template compiler

### Step 7.6: Template Configuration

**Tasks**:
1. Implement `templateSettings` structure
2. Support custom delimiters
3. Support `variable` option
4. Support `imports` option
5. Implement variable name validation

**Deliverables**:
- Template configuration system

### Step 7.7: FP Conversion System

**Tasks**:
1. Create FP mapping data:
   - Arity mappings
   - Argument reorder mappings
   - Immutability wrappers
2. Implement `baseConvert` for method conversion
3. Implement auto-currying
4. Implement argument reordering

**Deliverables**:
- FP conversion infrastructure

### Step 7.8: FP Build

**Tasks**:
1. Convert all methods to FP variants
2. Implement placeholder support
3. Create `fp` module export
4. Wrap mutating methods with immutable versions

**Deliverables**:
- Complete FP variant

### Step 7.9: Mixin System

**Tasks**:
1. Implement `mixin(source, options)` function
2. Add methods to library and prototype
3. Support `chain` option
4. Handle method binding

**Deliverables**:
- Extension system

---

## Phase 8: Testing, Build & Distribution

**Duration**: 5-7 days
**Requirements Addressed**: REQ-TST-001 through REQ-TST-010, REQ-SEC-001 through REQ-SEC-005

### Step 8.1: Unit Test Suite

**Tasks**:
1. Set up test framework (Jest/Mocha)
2. Create test files for each function category
3. Test normal inputs
4. Test edge cases (null, undefined, NaN, empty)
5. Test return types

**Deliverables**:
- Unit tests for all functions
- Test coverage report

### Step 8.2: Edge Case Tests

**Tasks**:
1. Test sparse arrays
2. Test circular references
3. Test large arrays (>200 elements)
4. Test Unicode strings (emoji, combining marks)
5. Test special numbers (NaN, Infinity, -0)

**Deliverables**:
- Edge case test suite

### Step 8.3: Integration Tests

**Tasks**:
1. Test chaining sequences
2. Test lazy evaluation
3. Test FP variant
4. Test template system
5. Test mixin functionality

**Deliverables**:
- Integration test suite

### Step 8.4: Module Loading Tests

**Tasks**:
1. Test UMD loading (browser)
2. Test CommonJS loading (Node.js)
3. Test ES Module loading
4. Test AMD loading (RequireJS)

**Deliverables**:
- Module loading tests

### Step 8.5: Security Tests

**Tasks**:
1. Test prototype pollution prevention
2. Test path injection prevention
3. Test template security
4. Test variable name validation

**Deliverables**:
- Security test suite

### Step 8.6: Performance Tests

**Tasks**:
1. Benchmark core operations
2. Test large array optimization threshold
3. Test lazy evaluation performance
4. Compare against performance requirements

**Deliverables**:
- Performance benchmarks

### Step 8.7: Build Configuration

**Tasks**:
1. Configure Rollup/Webpack for UMD build
2. Configure minification (Terser)
3. Create build scripts for:
   - Full build
   - Core build
   - FP build
   - Per-method builds (optional)
4. Generate source maps

**Deliverables**:
- Build configuration
- Build scripts

### Step 8.8: Documentation

**Tasks**:
1. Generate API documentation
2. Create usage examples
3. Document module formats
4. Create changelog

**Deliverables**:
- API documentation
- README file

### Step 8.9: Distribution Setup

**Tasks**:
1. Prepare npm package
2. Create dist folder structure
3. Set up CI/CD (optional)
4. Prepare release

**Deliverables**:
- Distribution-ready package

---

## Timeline Summary

| Phase | Duration | Dependencies |
|-------|----------|--------------|
| Phase 1: Core Infrastructure | 2-3 days | None |
| Phase 2: Internal Utilities | 3-4 days | Phase 1 |
| Phase 3: Lang Functions | 3-4 days | Phase 2 |
| Phase 4: Array & Collection | 5-7 days | Phase 2, 3 |
| Phase 5: Object & String | 4-5 days | Phase 2, 3 |
| Phase 6: Function & Util | 4-5 days | Phase 2, 3 |
| Phase 7: Chaining, Template, FP | 5-7 days | Phase 3-6 |
| Phase 8: Testing & Build | 5-7 days | Phase 1-7 |

**Total Estimated Duration**: 32-42 days

---

## Critical Path

1. Phase 1 → Phase 2 → Phase 3 (foundation)
2. Phase 3 → Phases 4, 5, 6 (can be parallelized)
3. Phases 4-6 → Phase 7 (requires all functions)
4. Phase 7 → Phase 8 (final assembly and testing)

---

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| Scope creep | Strict adherence to API_REFERENCE.md |
| Performance issues | Early benchmarking in Phase 4 |
| Edge case bugs | Comprehensive edge case tests |
| Module compatibility | Early module loading tests |
| Security vulnerabilities | Security testing throughout |

---

## Verification Checkpoints

After each phase, verify:
- [ ] All deliverables completed
- [ ] Unit tests pass
- [ ] No regression in existing functionality
- [ ] Requirements addressed as listed

---

## Notes for Implementers

1. **Start with internal utilities** - They are used throughout
2. **Test as you go** - Don't defer all testing to Phase 8
3. **Profile early** - Identify performance issues before they compound
4. **Follow specifications exactly** - Ambiguities documented in AMBIGUITIES_ASSUMPTIONS.md
5. **No copying** - All code must be independently written per PROHIBITED_CONTENT.md
