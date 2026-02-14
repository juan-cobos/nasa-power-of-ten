# Rule Rationales

Detailed rationales from Gerard J. Holzmann's original paper. Read this file when a user asks *why* a rule exists or when justifying a rule during code review.

## Rule 1 — Simple Control Flow

Simpler control flow translates into stronger capabilities for verification and often results in improved code clarity. Without recursion, the call graph is guaranteed acyclic, which can be exploited by code analyzers and directly helps prove that all executions that should be bounded are in fact bounded. Early error returns are acceptable — the rule does not require single point of return.

## Rule 2 — Fixed Upper Bound on All Loops

The absence of recursion and the presence of loop bounds prevents runaway code. This does not apply to iterations that are *meant* to be non-terminating (e.g., a process scheduler) — in those cases, the reverse rule applies: it should be statically provable that the iteration *cannot* terminate. One way to support the rule is to add an explicit upper-bound to all loops with variable iteration counts. When the upper-bound is exceeded, an assertion failure is triggered and the function returns an error.

## Rule 3 — No Dynamic Memory Allocation After Init

Memory allocators such as `malloc` and garbage collectors often have unpredictable behavior that can significantly impact performance. A notable class of coding errors stems from mishandling of memory allocation and free routines: forgetting to free memory, use-after-free, allocating more than available, overstepping boundaries. Forcing all applications to live within a fixed, pre-allocated area of memory eliminates many of these problems. In the absence of recursion (Rule 1), an upper-bound on stack memory use can be derived statically.

## Rule 4 — Max ~60 Lines Per Function

Each function should be a logical unit that is understandable and verifiable as a unit. It is much harder to understand a logical unit that spans multiple screens or multiple pages. Excessively long functions are often a sign of poorly structured code.

## Rule 5 — Minimum 2 Assertions Per Function

Statistics for industrial coding efforts indicate that unit tests often find at least one defect per 10 to 100 lines of code. The odds of intercepting defects increase with assertion density. Assertions verify pre- and post-conditions, parameter values, return values, and loop-invariants. Because assertions are side-effect free, they can be selectively disabled after testing in performance-critical code.

## Rule 6 — Smallest Possible Scope

If an object is not in scope, its value cannot be referenced or corrupted. If an erroneous value must be diagnosed, fewer statements where the value could have been assigned means easier diagnosis. The rule discourages reuse of variables for multiple incompatible purposes.

## Rule 7 — Check Every Return Value

This is the most frequently violated rule. In its strictest form, even `printf` and `close` return values must be checked. If the response to an error would be no different than the response to success, explicitly cast to `(void)`. Standard libraries famously violate this rule with grave consequences — e.g., `strlen(0)` or `strcat(s1, s2, -1)`.

## Rule 8 — Restricted Preprocessor

The C preprocessor is a powerful obfuscation tool that can destroy code clarity and befuddle text-based checkers. With just 10 conditional compilation directives, there could be up to 2^10 (1024) possible versions of the code, each requiring testing.

## Rule 9 — Restricted Pointers

Pointers are easily misused, even by experienced programmers. They make it hard to follow or analyze data flow, especially for static analyzers. Function pointers can seriously restrict the types of checks static analyzers can perform — for instance, if function pointers are used, it can become impossible to prove absence of recursion.

## Rule 10 — Zero Warnings, Daily Static Analysis

There is no excuse for any software development effort not to make use of readily available static analysis tools. The rule of zero warnings applies even when the analyzer gives an erroneous warning — the code causing the confusion should be rewritten to be more trivially valid. Many developers have been caught assuming a warning was invalid, only to realize the message was valid for less obvious reasons.
