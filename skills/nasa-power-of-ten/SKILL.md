---
name: nasa-power-of-ten
description: "Enforce strict coding discipline on any C or C++ code. Use whenever writing, reviewing, or auditing C/C++ code. Applies NASA JPL's Power of Ten rules as a general-purpose quality bar: no recursion, bounded loops, no dynamic allocation after init, short functions, mandatory assertions, checked return values, restricted preprocessor and pointers, and zero compiler/static-analysis warnings."
---

# NASA Power of Ten

Enforce all 10 rules from Gerard J. Holzmann's "Power of Ten — Rules for Developing Safety Critical Code" (NASA/JPL Laboratory for Reliable Software).

For detailed rationales behind each rule, see [references/rationales.md](references/rationales.md).

## Workflow

1. **User provides code or a directory?** → Audit mode (check compliance)
2. **User asks to write code?** → Generation mode (enforce all rules)

## The 10 Rules

### 1. No Recursion, No goto

- Ban `goto`, `setjmp`, `longjmp`, and direct or indirect recursion.
- The call graph must be a DAG (acyclic).
- Early error returns are fine.

### 2. Fixed Upper Bound on All Loops

- Every `for`, `while`, `do-while` must have a statically provable upper bound.
- When the bound is not obvious, add an explicit guard:

```c
for (int i = 0; i < MAX_ITEMS && list[i] != NULL; i++) {
    if (!c_assert(i < MAX_ITEMS)) { return ERR_OVERFLOW; }
    // ...
}
```

### 3. No Dynamic Allocation After Init

- No `malloc`, `calloc`, `realloc`, or `free` after initialization.
- All memory is statically allocated or allocated once in an init phase.

### 4. Max 60 Lines Per Function

- One statement per line, one declaration per line.
- Each function is a single verifiable logical unit.

### 5. Minimum 2 Assertions Per Function

- Side-effect free, defined as Boolean tests.
- On failure, return an error — never silently continue.
- Trivially true assertions (`assert(true)`) are forbidden.

```c
#define c_assert(e) ((e) ? (true) : \
    tst_debugging("%s,%d: assertion '%s' failed\n", \
    __FILE__, __LINE__, #e), false)

int process_data(const uint8_t *buf, size_t len) {
    if (!c_assert(buf != NULL))  { return ERR_NULL; }
    if (!c_assert(len <= MAX_BUF)) { return ERR_SIZE; }
    // ...
}
```

### 6. Smallest Possible Scope

- Declare variables at the narrowest scope possible.
- No reuse for incompatible purposes.

### 7. Check Every Return Value

- Check every non-void return value.
- Validate all parameters at function entry.
- To intentionally ignore: `(void)printf(...)` with a comment.

### 8. Restricted Preprocessor

- Only `#include` and simple `#define`.
- No token pasting (`##`), no variadic macros (`...`/`__VA_ARGS__`), no recursive macros.
- Macros must expand to complete syntactic units.
- At most 1-2 `#ifdef` beyond include guards.

### 9. Restricted Pointers, No Function Pointers

- Max one level of dereferencing — no `**p` in expressions.
- No hiding dereferences in `typedef` or `#define`.
- Function pointers are banned.

### 10. Zero Warnings, Daily Static Analysis

- Compile with `-Wall -Wextra -Wpedantic -Werror`.
- Zero compiler warnings.
- Run static analysis daily (e.g., `cppcheck --enable=all`). Zero warnings.

## Audit Mode

When auditing existing code:

1. Read every `.c`, `.cpp`, `.h`, and `.hpp` file in scope.
2. Check each rule. For every violation report: rule number, file, line, description, and the exact fix.
3. Output a summary table:

```
| Rule | Status | Violations |
|------|--------|------------|
| 1    | PASS   | 0          |
| 2    | FAIL   | 2          |
| ...  | ...    | ...        |
```

**Example violation report:**

```
FAIL Rule 2 — src/parser.c:87 — while loop has no upper bound guard
  Fix: Add `if (++iter > MAX_PARSE_DEPTH) { return ERR_OVERFLOW; }`

FAIL Rule 4 — src/driver.c:init_system() — 94 lines
  Fix: Extract lines 45-78 into init_peripherals()

FAIL Rule 5 — src/comms.c:send_packet() — only 1 assertion (minimum 2)
  Fix: Add parameter validation `c_assert(packet_len <= MAX_PACKET_SIZE)`

FAIL Rule 7 — src/io.c:42 — write() return value unchecked
  Fix: `ssize_t n = write(fd, buf, len); if (!c_assert(n >= 0)) { return ERR_IO; }`
```

## Generation Mode

When writing new C/C++ code, enforce every rule. Verify mentally before producing output:

- [ ] No recursion, goto, setjmp, longjmp
- [ ] Every loop has a provable bound
- [ ] No malloc/free outside init
- [ ] Every function <= 60 lines
- [ ] >= 2 meaningful assertions per function
- [ ] All variables at narrowest scope
- [ ] All return values checked, all parameters validated
- [ ] Preprocessor limited to includes and simple defines
- [ ] Max 1 level of pointer dereference, no function pointers
- [ ] Compiles clean with -Wall -Wextra -Wpedantic -Werror
