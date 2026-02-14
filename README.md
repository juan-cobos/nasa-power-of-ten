# nasa-power-of-ten

An [Agent Skill](https://agentskills.io) that enforces **NASA JPL's "Power of Ten"** rules for writing safety-critical C code.

Based on the paper by **Gerard J. Holzmann** (NASA/JPL Laboratory for Reliable Software) — the same coding standard used for spacecraft flight software, nuclear systems, and aviation controls.

## The 10 Rules

| # | Rule | Enforcement |
|---|------|-------------|
| 1 | No recursion, no `goto`, no `setjmp`/`longjmp` | Call graph must be acyclic |
| 2 | All loops have a provable upper bound | Static bound or explicit `MAX_ITER` guard |
| 3 | No dynamic memory allocation after init | No `malloc`/`free` in runtime paths |
| 4 | Max ~60 lines per function | One statement/declaration per line |
| 5 | Minimum 2 assertions per function | Side-effect free, with recovery action |
| 6 | Data at smallest possible scope | No unnecessary globals |
| 7 | Check every return value | Unchecked calls must cast to `(void)` |
| 8 | Restricted preprocessor use | No token pasting, variadic or recursive macros |
| 9 | Restricted pointer use, no function pointers | Max 1 level of dereferencing |
| 10 | Zero compiler warnings, daily static analysis | `-Wall -Wextra -Wpedantic -Werror` |

## Install

### Any agent (via npx)

```bash
npx skills add juan-cobos/nasa-power-of-ten
```

### Claude Code

```bash
claude plugin add juan-cobos/nasa-power-of-ten
```

Or via the marketplace — see [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json).

### Codex

See [`.codex/INSTALL.md`](.codex/INSTALL.md).

```bash
git clone https://github.com/juan-cobos/nasa-power-of-ten.git ~/.codex/nasa-power-of-ten
ln -s ~/.codex/nasa-power-of-ten/skills/nasa-power-of-ten ~/.agents/skills/nasa-power-of-ten
```

### OpenCode

See [`.opencode/INSTALL.md`](.opencode/INSTALL.md).

```bash
git clone https://github.com/juan-cobos/nasa-power-of-ten.git ~/.config/opencode/nasa-power-of-ten
ln -s ~/.config/opencode/nasa-power-of-ten/skills/nasa-power-of-ten ~/.config/opencode/skills/nasa-power-of-ten
```

### Other agents

Clone the repo and symlink `skills/nasa-power-of-ten` into your agent's skill discovery directory.

## Usage

### Audit existing code

```
/nasa-power-of-ten src/
```

The agent reads every `.c` and `.h` file, checks all 10 rules, and produces a violation report with exact fixes.

### Write compliant code

```
/nasa-power-of-ten
```

When invoked without arguments during code generation, the agent enforces all 10 rules on any C code it writes.

### Example audit output

```
| Rule | Status | Violations |
|------|--------|------------|
| 1    | PASS   | 0          |
| 2    | FAIL   | 2          |
| 3    | PASS   | 0          |
| 4    | FAIL   | 1          |
| 5    | FAIL   | 4          |
| 6    | PASS   | 0          |
| 7    | FAIL   | 3          |
| 8    | PASS   | 0          |
| 9    | PASS   | 0          |
| 10   | WARN   | 1          |

FAIL Rule 2 — src/parser.c:87 — while loop has no upper bound guard
  Fix: Add `if (++iter > MAX_PARSE_DEPTH) { return ERR_OVERFLOW; }`

FAIL Rule 4 — src/driver.c:init_system() — 94 lines
  Fix: Extract lines 45-78 into init_peripherals()
```

## Reference

Gerard J. Holzmann, *"The Power of Ten — Rules for Developing Safety Critical Code"*, NASA/JPL Laboratory for Reliable Software.

## License

MIT
