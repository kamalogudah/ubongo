# mruby

mruby is an embeddable, lightweight implementation of Ruby created by Yukihiro 'Matz' Matsumoto. It started as a government-funded research project in 2010 and reached 1.0 in February 2014 (2.0 in December 2018, 3.0 in 2020). Unlike MRI or JRuby, which are run via a CLI, mruby is designed to be embedded inside C applications — games, editors, embedded devices.

## What makes mruby different from MRI

| Feature | MRI (CRuby) | mruby |
|---|---|---|
| Invocation | CLI (`ruby`) | Embedded in C via `libmruby.a` |
| Gems | Dynamic (RubyGems + `require`) | Static (mrbgems, built at compile time) |
| `require` | Available | Not included by default |
| I/O classes | Standard library | Not in base; added via mrbgems |
| Bytecode files | JIT-compiled internally | Exportable with `mrbc` |
| GIL | Yes | Yes (single-threaded by design) |
| Build | Pre-compiled binary | Compiled from source with `rake` |

## Build tools

After compiling mruby (`rake clean all`), the `bin/` directory contains:

| Tool | Purpose |
|---|---|
| `mruby` | Run Ruby scripts with the mruby interpreter |
| `mirb` | Interactive Ruby shell (like `irb`), implemented in C |
| `mrbc` | Bytecode compiler — compiles `.rb` files to `.mrb` bytecode |
| `mruby-config` | Query build configuration |
| `mruby-strip` | Strip debug symbols from bytecode |

`libmruby.a` is the static library you link into your C application.

## mrb_state — the interpreter instance

Every mruby embedding starts by creating an `mrb_state`:

```c
#include <mruby.h>
#include <mruby/compile.h>

int main(void) {
  mrb_state *mrb = mrb_open();          // create interpreter
  mrb_load_string(mrb, "p 'Hello!'");   // execute Ruby code
  mrb_close(mrb);                        // shut down interpreter
  return 0;
}
```

`mrb_state` holds all interpreter state. Most mruby API functions take it as their first argument.

## mrb_value — the universal Ruby object type

In C, every Ruby object is represented as an `mrb_value` union:

```c
typedef struct mrb_value {
  union {
    mrb_float f;   // Float
    void *p;       // pointer (String, Array, Hash, Object, Class...)
    mrb_int i;     // Integer or immediate values
    mrb_sym sym;   // Symbol (32-bit unsigned int)
  } value;
  enum mrb_vtype tt;   // type tag
} mrb_value;
```

The type tag `tt` discriminates between types. Key values from `mrb_vtype`:

| `mrb_vtype` | Ruby class |
|---|---|
| `MRB_TT_INTEGER` | Integer |
| `MRB_TT_FLOAT` | Float |
| `MRB_TT_SYMBOL` | Symbol |
| `MRB_TT_STRING` | String |
| `MRB_TT_ARRAY` | Array |
| `MRB_TT_HASH` | Hash |
| `MRB_TT_OBJECT` | Generic object |
| `MRB_TT_CLASS` | Class |
| `MRB_TT_MODULE` | Module |
| `MRB_TT_PROC` | Proc/block |
| `MRB_TT_TRUE` / `MRB_TT_FALSE` / `MRB_TT_UNDEF` | true / false / nil |

Check type with `mrb_type(val) == MRB_TT_STRING` or use predicates like `mrb_string_p(val)`.

## Type conversion: C ↔ Ruby

### C → Ruby (creating mrb_value)

```c
mrb_value iv = mrb_fixnum_value(42);         // C int → Ruby Integer
mrb_value fv = mrb_float_value(mrb, 3.14);  // C float → Ruby Float
mrb_value tv = mrb_true_value();
mrb_value nv = mrb_nil_value();
```

### Ruby → C (extracting from mrb_value)

```c
mrb_int  i = mrb_fixnum(val);   // Ruby Integer → mrb_int
mrb_float f = mrb_float(val);   // Ruby Float → mrb_float
```

### Full type correspondence

| Ruby value | C type | Storage in mrb_value |
|---|---|---|
| Integer | `mrb_int` | Immediate |
| Float | `mrb_float` | Immediate |
| String | `char *` | Pointer |
| Symbol | `mrb_sym` | Immediate (uint32_t) |
| true/false | `mrb_int` | Immediate |
| Array | `RArray` | Pointer |
| Hash | `RHash` | Pointer |
| Object | `RObject` | Pointer |
| Class | `RClass` | Pointer |

## Executing Ruby code from C

```c
// Simple string execution
mrb_load_string(mrb, "1 + 2");

// With shared context (local variables persist across calls)
mrbc_context *cxt = mrbc_context_new(mrb);
mrb_load_string_cxt(mrb, "a = 2*3", cxt);
mrb_load_string_cxt(mrb, "a", cxt);   // returns 6 — a persists
mrbc_context_free(mrb, cxt);

// Call a Ruby method from C
mrb_value result = mrb_funcall(mrb, receiver, "method_name", argc, arg1, arg2);
```

## Defining classes and modules from C

```c
#include <mruby/class.h>

// Define class Foo inheriting from Object
struct RClass *foo = mrb_define_class(mrb, "Foo", mrb->object_class);

// Define class Bar < Foo
struct RClass *bar = mrb_define_class(mrb, "Bar", foo);

// Define module Buz
struct RClass *buz = mrb_define_module(mrb, "Buz");

// Nested: Foo::Buz::Bar
struct RClass *outer = mrb_class_get(mrb, "Foo");
mrb_define_class_under(mrb, outer, "Inner", mrb->object_class);

// Include module into class
mrb_include_module(mrb, foo_class, buz_mod);
```

## Defining methods from C

The core API:

```c
// instance method
mrb_define_method(mrb, klass, "method_name", c_function, MRB_ARGS_REQ(1));

// class method
mrb_define_class_method(mrb, klass, "method_name", c_function, MRB_ARGS_REQ(1));

// module function (like Kernel#puts)
mrb_define_module_function(mrb, mod, "method_name", c_function, MRB_ARGS_REQ(1));
```

Every C function implementing a Ruby method has this signature (`mrb_func_t`):

```c
mrb_value my_method(mrb_state *mrb, mrb_value self) {
  mrb_float deg;
  mrb_get_args(mrb, "f", &deg);   // extract arguments
  return mrb_float_value(mrb, deg * 9.0 / 5.0 + 32.0);
}
```

### mrb_get_args format string

| Char | Ruby type | C type |
|---|---|---|
| `o` | Object | `mrb_value` |
| `S` | String | `mrb_value` |
| `i` | Integer | `mrb_int` |
| `f` | Float | `mrb_float` |
| `b` | Boolean | `mrb_bool` |
| `n` | Symbol | `mrb_sym` |
| `A` | Array | `mrb_value` |
| `H` | Hash | `mrb_value` |
| `&` | Block | `mrb_value` |
| `*` | Rest args | `mrb_value*, mrb_int` |
| `\|` | Optional separator | — |

### Argument count macros

```c
MRB_ARGS_REQ(n)      // exactly n required
MRB_ARGS_OPT(n)      // n optional
MRB_ARGS_ARG(n1,n2)  // n1 required + n2 optional
MRB_ARGS_NONE()      // no arguments
MRB_ARGS_ANY()       // arbitrary
MRB_ARGS_BLOCK()     // accepts a block
```

## Instance variables from C

```c
// Set @degree = val
mrb_iv_set(mrb, self, mrb_intern_lit(mrb, "@degree"), deg_val);

// Get @degree
mrb_value deg_val = mrb_iv_get(mrb, self, mrb_intern_lit(mrb, "@degree"));
```

## Memory management and GC

mruby uses mark-and-sweep GC (similar to MRI). It runs automatically when memory is low but can be triggered manually:

```c
mrb_incremental_gc(mrb);  // one incremental step
mrb_full_gc(mrb);         // full collection
```

### GC Arena

When C code creates many Ruby objects, the GC can't see C-stack references. The **GC Arena** is a protected region that keeps recently created objects alive during C execution. If you create more than ~100 objects, you may get an arena overflow.

Use `mrb_gc_arena_save`/`mrb_gc_arena_restore` to control the arena in loops:

```c
int arena_idx = mrb_gc_arena_save(mrb);
for (int i = 0; i <= 120; i++) {
  mrb_value val = mk_str(mrb, i);
  mrb_p(mrb, val);
  mrb_gc_arena_restore(mrb, arena_idx);  // discard objects after each iteration
}
```

## mrbgems — mruby's package system

mrbgems are mruby's equivalent of RubyGems, but statically linked at build time. They do not use `require` at runtime.

An mrbgem has this directory structure:

```
gem-name/
  include/      # C header files
  mrblib/       # Ruby scripts (compiled to bytecode at build)
  src/          # C source
  test/         # Ruby test files
  mrbgem.rake   # gem spec
```

`mrbgem.rake` example:

```ruby
MRuby::Gem::Specification.new('mruby-hello') do |spec|
  spec.license = 'MIT'
  spec.author  = 'Team Yamanekko'
  spec.summary = 'say hello'
end
```

Each mrbgem provides `mrb_xxx_gem_init(mrb_state*)` (init) and `mrb_xxx_gem_final(mrb_state*)` (teardown) functions that mruby calls automatically.

### Adding mrbgems to a build

In `build_config/default.rb` (or a custom config file):

```ruby
MRuby::Build.new do |conf|
  conf.gem :core => 'mruby-eval'               # from mruby core
  conf.gem :github => 'mattn/mruby-onig-regexp' # from GitHub
  conf.gem "#{MRUBY_ROOT}/../my-gem"            # local path
  conf.gembox 'full-core'                        # all core gems
end
```

## Relationship to MRI internals

mruby uses the same conceptual object model as MRI but with a C-first API:
- **mrb_value** replaces MRI's `VALUE` (a pointer-sized type)
- **RClass, RObject, RArray, RHash** mirror MRI's C structs directly
- **mrb_vtype** mirrors MRI's `ruby_value_type`
- No boxing in the default build — integers and floats stored inline in the union

See [[ruby-internals]] for MRI's equivalent internals (`RValue`, `RVALUE`, `rb_control_frame_t`).

## Contradictions / differences to note

- mruby's `Fixnum` and `Float` were previously separate (like MRI pre-3.x), but the latest mruby version unifies them as `Integer` — consistent with MRI 3.x ([[ruby-classes-objects]]).
- mruby lacks `require` and most standard I/O library by default; these must be added as mrbgems. This is by design for embedded use, not an omission.

## Related

- [[ruby-language]] — MRI, JRuby, and mruby as Ruby runtimes
- [[ruby-internals]] — MRI's internal object model (RVALUE, YARV, GC) which mruby mirrors
- [[ruby-classes-objects]] — Ruby class and object model from the programmer's perspective
- [[ruby-modules-mixins]] — module/include concepts that translate to `mrb_include_module`
