# Compilation Log

Tracks which raw sources were processed, which wiki pages were created or updated, and when each session ran.

---

## Session 1 — 2026-06-17

**Sources processed:**

| File | Type |
|---|---|
| `raw/dry-rb.md` | Markdown |
| `raw/dry-auto_inject.md` | Markdown |
| `raw/dry-cli.md` | Markdown |
| `raw/dry-core.md` | Markdown |
| `raw/dry-configurable.md` | Markdown |
| `raw/dry-effects.md` | Markdown |
| `raw/dry-events.md` | Markdown |

**Pages created (17):**

- `algebraic-effects.md`
- `cli-arguments.md`
- `cli-callbacks.md`
- `cli-commands.md`
- `cli-options.md`
- `cli-subcommands.md`
- `cli-variadic-arguments.md`
- `dependency-injection.md`
- `dry-auto-inject.md`
- `dry-cli.md`
- `dry-configurable.md`
- `dry-core.md`
- `dry-effects.md`
- `dry-events.md`
- `dry-rb.md`
- `injection-strategies.md`
- `ioc-container.md`

**Pages updated:** none (first session)

---

## Session 2 — 2026-06-17 to 2026-06-30

**Sources processed:**

| File | Type | Book / Author |
|---|---|---|
| `raw/programming-ruby-3.3-5th-edition_P1.0.pdf` | PDF | *Programming Ruby 3.3* — Noel Rappin with Dave Thomas |
| `raw/Working With Ruby Threads.pdf` | PDF | *Working With Ruby Threads* — Jesse Storimer |
| `raw/Working With TCP Sockets.pdf` | PDF | *Working With TCP Sockets* — Jesse Storimer |
| `raw/Working With Unix Processes.pdf` | PDF | *Working With Unix Processes* — Jesse Storimer |
| `raw/Pat_Shaughnessy-Ruby_Under_a_Microscope-EN.pdf` | PDF | *Ruby Under a Microscope* — Pat Shaughnessy |
| `raw/The Odin Project _Ruby Blocks.md` | Markdown | The Odin Project (blocks/procs/lambdas tutorial) |

**Pages created (11):**

- `ruby-language.md`
- `ruby-classes-objects.md`
- `ruby-blocks-procs-lambdas.md` *(merged Pickaxe Book + Odin Project content)*
- `ruby-modules-mixins.md`
- `ruby-exceptions.md`
- `ruby-pattern-matching.md`
- `ruby-metaprogramming.md`
- `ruby-threads.md`
- `ruby-internals.md`
- `unix-processes.md`
- `tcp-sockets.md`

**Pages updated:** none

**Notes:**
- The Odin Project markdown and Pickaxe Book chapter 5 both covered blocks/procs/lambdas; content was merged into a single comprehensive page.

---

## Session 3 — 2026-07-01

**Sources processed:**

| File | Type | Book / Author |
|---|---|---|
| `raw/Eric_Weinstein-Ruby_Wizardry-EN.pdf` | PDF | *Ruby Wizardry* — Eric Weinstein |
| `raw/M Ruby.pdf` | PDF | *mruby handbook* — Team Yamanekko |

**Pages created (1):**

- `mruby.md`

**Pages updated (1):**

- `ruby-language.md` — added `[[mruby]]` link in the runtimes section

**Notes:**
- *Ruby Wizardry* is a children's introduction to Ruby (variables, strings, arrays, hashes, loops, OOP basics). All concepts were already fully documented from Session 2 sources. No new pages needed.
- *mruby handbook* introduced substantive new content: the C embedding API, `mrb_value` type system, mrbgems, and GC arena — none of which had prior coverage.

**No contradictions found** between Session 3 sources and existing wiki pages.

---

## Sources not yet processed

None — all files currently in `raw/` have been compiled.

---

## Page count

| Session | Pages created | Running total |
|---|---|---|
| Session 1 | 17 | 17 |
| Session 2 | 11 | 28 |
| Session 3 | 1 | 29 |
| *index.md, log.md* | *2 (meta)* | *31* |
