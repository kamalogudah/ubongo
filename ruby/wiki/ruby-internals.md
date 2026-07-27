# Ruby Internals

*Ruby Under a Microscope* (Pat Shaughnessy) documents how MRI (CRuby) executes Ruby code. Understanding the internals helps reason about performance, garbage collection, and the object model.

## Execution pipeline

```
Source code
    ↓ Tokenization   (parser_yylex / Ripper)
Token stream
    ↓ Parsing        (LALR grammar / Bison → Ripper)
Abstract Syntax Tree (AST)
    ↓ Compilation    (Ruby 1.9+ / YARV)
YARV bytecode
    ↓ Execution      (YARV virtual machine)
Result
```

**Ruby 1.8** interpreted the AST directly — slow. **Ruby 1.9** introduced YARV (Yet Another Ruby VM), which compiles to bytecode first. This gave a major performance boost.

## Tokenization

The tokenizer (`parser_yylex` in C) scans the source character by character, producing tokens like `tIDENTIFIER`, `tINTEGER`, `kDEF`, `kEND`. You can inspect tokens with Ripper:

```ruby
require 'ripper'
Ripper.lex("puts 'hello'")
```

## Parsing

The parser uses an LALR algorithm (same family as yacc/bison) with Ruby's grammar rules. It builds an **Abstract Syntax Tree** from the token stream. Inspect the AST:

```ruby
Ripper.sexp("puts 'hello'")
```

## YARV — Yet Another Ruby VM

YARV compiles the AST to a stack-based bytecode instruction set. View instructions with:

```ruby
puts RubyVM::InstructionSequence.compile("x = 1 + 2").disasm
```

Key YARV concepts:
- **Internal stack** — operands pushed/popped during evaluation
- **Local table** — maps local variable names to stack offsets
- **Control frames** (`rb_control_frame_t`) — one frame per method call, including blocks
- **Environment pointer** (`EP`) — allows blocks to access outer local variables (closures)

## Objects in C — RValue

Every Ruby object is represented by an `RVALUE` union in C. The union contains different struct types depending on the object class:

| Ruby type | C struct |
|---|---|
| Generic object | `RObject` (stores `klass` pointer + ivars) |
| Class / Module | `RClass` (method table, superclass chain) |
| String | `RString` |
| Array | `RArray` |
| Hash | `RHash` |
| Float | `RFloat` |
| Fixnum/Symbol | Stored inline as tagged integers (no heap allocation) |

Each `RObject` contains:
- `klass` — pointer to the class's `RClass`
- `ivptr` — pointer to array of instance variable values (matched by index via `RClass`'s ivar map)

## Class internals — RClass

An `RClass` contains:
- `super` — pointer to the superclass `RClass`
- `m_tbl` — method table (hash from method name → method body)
- `iv_index_tbl` — maps ivar names to indices

When you `include` a module, Ruby creates a hidden **internal copy** of the module's `RClass` and inserts it into the superclass chain, just above the original class. Module instances themselves are not copied — only the class structure wrapper is.

`Module#prepend` inserts the copy *below* the class in the chain.

## Method lookup algorithm

When a method is called on an object:

1. Find `klass` from the receiver's `RObject`
2. Check `klass.m_tbl` for the method name
3. If not found, follow `klass.super` and repeat
4. If not found anywhere, call `method_missing`

**Method caches** speed this up:
- **Inline method cache** — cached at each call site in the bytecode (invalidated when any class changes)
- **Global method cache** — global hash of (class, method_name) → method body (cleared on any method definition)

## Blocks and closures

A block is not a proc or lambda — it's represented by two C structures:
- `rb_block_t` — holds the bytecode sequence pointer and the **environment pointer** (EP)
- `rb_control_frame_t` — the execution context (pushed on the Ruby stack when entering a frame)

The EP is what makes closures work: when a block references outer local variables, it follows the EP to find the outer frame's local variables. This "dynamic variable access" is how Ruby closures capture their environment.

## Hash table internals

Ruby's `Hash` uses a custom hash table (not a generic one):
- Default capacity: 8 slots (57 and 67 are magic numbers related to rehashing prime selection)
- **Collision resolution**: chaining
- **Rehashing**: when load factor exceeds a threshold, the table doubles and all entries are rehashed
- Symbol keys get a fast path — symbols are interned, so comparison is a pointer equality check

## Garbage collection — MRI

MRI uses a **mark-and-sweep** GC:

1. **Mark phase** — starting from roots (stack, globals, constants), mark every reachable `RVALUE`
2. **Sweep phase** — scan all `RVALUE`s; any unmarked → add to free list

The GC maintains **multiple free lists** (one per `RVALUE` size) to reduce fragmentation.

**Lazy sweeping** — MRI defers the sweep phase, sweeping only as many pages as needed to satisfy the current allocation request. This spreads GC pauses across time.

### Generational GC (Ruby 2.1+)

Based on the **weak generational hypothesis**: most objects die young.

- **Young generation** — recently allocated objects; collected frequently
- **Old generation** — objects that survive a collection are promoted; collected less often

Young GC (minor) is fast because it only traces young objects. **Write barriers** detect when an old object references a new one, ensuring young objects referenced by old ones are not incorrectly collected.

### Incremental GC (Ruby 2.2+)

Splits marking into incremental steps to reduce individual pause times.

### GC in JRuby / Rubinius

- **JRuby** — uses the JVM's GC (G1, ZGC, etc.); generational, concurrent, tunable via JVM flags
- **Rubinius** — copying GC using the semi-space algorithm for young objects; mark-and-sweep or mark-compact for mature objects

## JRuby internals

JRuby compiles Ruby to Java bytecode, then to native machine code via the JVM's JIT. Ruby classes map to Java classes. True parallel threads because JVM has no GIL. Copy-on-Write is not available (JVM strings are immutable/shared differently).

## Related

- [[ruby-language]] — execution pipeline overview
- [[ruby-classes-objects]] — class and object concepts from the programmer's perspective
- [[ruby-modules-mixins]] — how include/prepend modify the method lookup chain
- [[ruby-metaprogramming]] — what happens when you call `define_method`, `class_eval`, etc.
- [[ruby-threads]] — GIL and why MRI threads don't parallelize CPU work
