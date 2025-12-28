# Prohibited Content

This document outlines content that must NOT be copied, referenced, or derived from existing implementations when creating a clean-room implementation based on this CSP.

## Purpose

Clean-room implementation requires that all code be written independently, without access to or knowledge of existing implementations. This document helps ensure legal compliance and true independence of the implementation.

---

## 1. Source Code Prohibition

### 1.1 Direct Code Copying

**PROHIBITED**:
- Copying any JavaScript/TypeScript source code from existing implementations
- Copying code structures or patterns that are specific to existing implementations
- Using decompiled, deobfuscated, or reverse-engineered code

**Examples of prohibited content**:
- Function bodies from original source
- Helper functions and internal utilities
- Optimization algorithms specific to implementations
- Error handling code patterns

### 1.2 Variable and Function Names

**PROHIBITED**:
- Using internal variable names from existing implementations
- Using internal function names that are not part of the public API
- Using internal constant names

**ALLOWED**:
- Public API function names (documented in API_REFERENCE.md)
- Standard JavaScript/ECMAScript names
- Industry-standard naming conventions

### 1.3 Comments and Documentation Strings

**PROHIBITED**:
- Copying JSDoc comments from original source
- Copying inline comments
- Copying code organization comments

**ALLOWED**:
- Writing original documentation based on behavioral specifications
- Using standard JSDoc format with original descriptions

---

## 2. Documentation Prohibition

### 2.1 API Documentation

**PROHIBITED**:
- Copying descriptions verbatim from original documentation
- Copying examples exactly as shown in original docs
- Copying parameter descriptions word-for-word

**ALLOWED**:
- Describing behavior in your own words
- Creating original examples that demonstrate the same behavior
- Using the same parameter names when they match the public API

### 2.2 README and Guides

**PROHIBITED**:
- Copying README content
- Copying usage guides
- Copying changelog entries

---

## 3. Test Prohibition

### 3.1 Test Cases

**PROHIBITED**:
- Copying test case code
- Copying test data arrays/objects
- Copying assertion patterns specific to original implementation

**ALLOWED**:
- Writing original tests that verify the same behavior
- Using standard test patterns
- Using similar input values to test edge cases (e.g., testing with NaN is common practice)

### 3.2 Test Organization

**PROHIBITED**:
- Copying test file structure
- Copying test suite organization
- Copying test helper functions

---

## 4. Implementation Details Prohibition

### 4.1 Algorithms

**PROHIBITED**:
- Copying implementation-specific algorithms
- Copying optimization techniques unique to existing implementations
- Copying data structure implementations

**ALLOWED**:
- Using standard algorithms (e.g., Fisher-Yates shuffle)
- Using algorithms from public academic sources
- Using ECMAScript specification algorithms

### 4.2 Internal Constants

**PROHIBITED**:
- Copying magic numbers without understanding their purpose
- Copying threshold values without independent analysis
- Copying internal flag values

**ALLOWED**:
- Using standard constants (e.g., MAX_SAFE_INTEGER)
- Deriving constants based on documented behavior
- Using constants from ECMAScript specification

### 4.3 Regular Expressions

**PROHIBITED**:
- Copying regular expressions from original source
- Copying regex patterns for parsing

**ALLOWED**:
- Writing original regex based on documented behavior
- Using standard regex patterns for common tasks
- Using regex from public standards (Unicode, etc.)

---

## 5. Configuration Prohibition

### 5.1 Build Configuration

**PROHIBITED**:
- Copying webpack/rollup configurations
- Copying babel configurations
- Copying package.json scripts verbatim

**ALLOWED**:
- Standard build tool configurations
- Common configuration patterns

### 5.2 Lint/Style Configuration

**PROHIBITED**:
- Copying linting configurations
- Copying style guide rules

---

## 6. Error Messages Prohibition

**PROHIBITED**:
- Copying error message strings
- Copying error formatting patterns

**ALLOWED**:
- Writing original error messages that convey similar meaning
- Using standard JavaScript error messages

---

## 7. Naming Conventions Prohibition

### 7.1 Internal Naming

**PROHIBITED**:
- Using internal naming patterns (e.g., `base*`, `create*` prefixes)
- Using specific internal constant naming

**ALLOWED**:
- Using your own consistent naming convention
- Using standard JavaScript naming conventions

### 7.2 File Naming

**PROHIBITED**:
- Copying file naming patterns for internal files
- Copying directory structure naming

**ALLOWED**:
- Using similar names for public-facing modules
- Standard file naming conventions

---

## 8. Code Style Prohibition

**PROHIBITED**:
- Copying specific code formatting
- Copying brace style if unique to implementation
- Copying comment style

**ALLOWED**:
- Standard code styles (Airbnb, Standard, etc.)
- Team-specific style guides

---

## 9. Architecture Prohibition

### 9.1 Module Structure

**PROHIBITED**:
- Copying internal module organization
- Copying internal dependency graph

**ALLOWED**:
- Designing independent architecture based on ARCHITECTURE.md
- Standard modular patterns

### 9.2 Wrapper Implementation

**PROHIBITED**:
- Copying wrapper class implementation
- Copying lazy evaluation implementation

**ALLOWED**:
- Independent implementation based on behavioral specifications
- Standard iterator/generator patterns

---

## 10. What IS Allowed

The following ARE allowed when implementing from this CSP:

### 10.1 Public API Names
- Function names: `map`, `filter`, `reduce`, `chunk`, etc.
- Parameter names: `array`, `collection`, `iteratee`, etc.
- Property names: `VERSION`, `templateSettings`
- Alias names: `each`, `first`, `extend`, etc.

### 10.2 Standard Algorithms
- Fisher-Yates shuffle (well-documented public algorithm)
- Binary search (standard algorithm)
- Quicksort/Mergesort (standard algorithms)
- Deep comparison algorithms (standard approach)

### 10.3 ECMAScript Specifications
- Type conversion rules
- Property iteration order
- Equality comparisons
- Math operations

### 10.4 Industry Standards
- HTML entity encoding (W3C standard)
- Unicode processing (Unicode Consortium)
- Module formats (CommonJS, AMD, ES Modules)

### 10.5 Behavioral Specifications
- All content in this CSP documents
- Expected input/output behavior
- Edge case handling requirements
- Error conditions

---

## 11. Verification Checklist

Before considering implementation complete, verify:

### 11.1 Code Verification
- [ ] No source code copied from existing implementations
- [ ] No internal function names from existing implementations
- [ ] No internal variable names from existing implementations
- [ ] No copied comments or documentation strings
- [ ] No copied regular expressions

### 11.2 Documentation Verification
- [ ] All documentation is originally written
- [ ] Examples are original (not copied from existing docs)
- [ ] README content is original

### 11.3 Test Verification
- [ ] Test cases are originally written
- [ ] Test organization is independent
- [ ] Test data is independently derived

### 11.4 Architecture Verification
- [ ] Internal structure is independently designed
- [ ] Algorithm implementations are independent
- [ ] Optimization strategies are independently developed

---

## 12. Consequences of Violation

Violating clean-room requirements may result in:

1. **Legal liability**: Copyright infringement claims
2. **License contamination**: Derivative work obligations
3. **Project rejection**: Failure to meet clean-room requirements
4. **Security concerns**: Inherited vulnerabilities

---

## 13. Guidance for Ambiguous Situations

When unsure whether something is prohibited:

1. **When in doubt, don't copy**: Write original code
2. **Document decisions**: Note why you made specific implementation choices
3. **Use public standards**: Prefer algorithms from textbooks or specifications
4. **Seek clarification**: If truly ambiguous, err on the side of caution

---

## 14. Clean-Room Process Attestation

When implementing from this CSP, it is recommended to:

1. Have developers attest they have not viewed original source code
2. Maintain development logs showing independent work
3. Document algorithm choices and their sources
4. Have code reviewed by someone familiar with clean-room requirements

---

## 15. References for Independent Implementation

### 15.1 Algorithm Sources
- Introduction to Algorithms (CLRS)
- The Art of Computer Programming (Knuth)
- ECMAScript Language Specification
- MDN Web Docs (for standard behaviors)

### 15.2 Standard Specifications
- ECMA-262 (ECMAScript)
- Unicode Standard
- HTML Living Standard (for entity encoding)
- CommonJS/AMD/UMD module specifications

### 15.3 Best Practices
- JavaScript Design Patterns (Addy Osmani)
- Clean Code (Robert Martin)
- Standard JavaScript style guides

---

## Summary

| Category | Prohibited | Allowed |
|----------|------------|---------|
| Source Code | All internal code | Public API signatures only |
| Documentation | Verbatim copies | Original descriptions |
| Tests | Test code/data | Independent tests |
| Algorithms | Implementation-specific | Standard algorithms |
| Constants | Internal magic numbers | ECMAScript constants |
| Regex | Copied patterns | Original patterns |
| Errors | Message strings | Similar meanings |
| Config | Copied configs | Standard configs |
| Architecture | Internal structure | Independent design |
| Names | Internal names | Public API names |

---

**Remember**: The goal of clean-room implementation is to create an independent work that achieves the same behavior without copying protected expression. When uncertain, always choose the more conservative interpretation.
