# `names-to-types` — implicit name typing

A project-wide configuration option that declares the implicit type of names. It
removes the need to repeat the same `name: Type` annotation across a project
when the same name always refers to the same type.

Motivation:
<https://kodare.net/2023/02/02/names-can-be-so-much-more.html>.

## Configuration

The mapping lives in `pyproject.toml` (or `ty.toml`) under
`[tool.ty.analysis.names-to-types]` as a table whose keys are Python
identifiers and whose values are dotted paths to a class.

```toml
[tool.ty.analysis.names-to-types]
user = "mypkg.User"
count = "builtins.int"
n = "int"            # bare names resolve against `builtins`
```

`name` must be a Python identifier. `fully.qualified.Type` is a dotted path to
a class. If the dotted path has no `.`, it is resolved against the `builtins`
module (so `n = "int"` is equivalent to `n = "builtins.int"`). Otherwise
everything before the last `.` is the module name and the last segment is the
symbol name. The resolved symbol's *instance* type is used (i.e., the entry
`x = "mypkg.Foo"` is equivalent to `x: Foo`, not `x: type[Foo]`).

## Scope

The mapping applies to every source file that is part of the project (i.e.,
every file for which `[tool.ty.analysis]` settings apply). The standard
`[[tool.ty.overrides]]` mechanism can be used to vary the mapping for specific
file patterns.

## Where the mapping applies

The mapping applies in four places:

1. **Plain assignments.** For `name = value`, when no explicit annotation
   exists for `name` (anywhere in scope), the mapping for `name` is treated as
   an implicit declaration. The resulting bound type is the mapped type, not
   the literal type of `value`. So with `count = "builtins.int"`:

   ```py
   count = 1
   reveal_type(count)    # int (not Literal[1])
   count = "oops"        # error: invalid-assignment
   ```

2. **Function parameters.** For `def f(name):` (no annotation on `name`,
   excluding `*args` / `**kwargs`), the mapping is applied as if the user had
   written `def f(name: Type):`. The implicit annotation is visible at the
   call site too, so `f(wrong_type_argument)` is a type error.

3. **Lambda parameters.** Same rule as function parameters.

4. **Attribute access.** For `obj.name`, when `name` appears in the mapping,
   the result type is the mapped type — a strong override, so a project can
   say once that `user` always means its own `User`.

   Except when `obj`'s class comes from outside the project. That class owns
   its attributes: `requests.Response.json` is a method, and a convention that
   `json` means `dict` must not turn it into one. A receiver whose class
   cannot be placed — a dynamic type, an unresolved name — keeps the mapping,
   since nothing else is known about the attribute either.

   To declare an attribute on someone else's class — the `user` Django's
   middleware puts on `HttpRequest`, say — use
   `[tool.ty.analysis.attribute-types]`, which is keyed by
   `module.path.Class.attribute` and therefore names the class it is about.

## Precedence

For each occurrence of a name, the precedence is:

1. An explicit annotation in source code (`name: T = ...`, `def f(name: T):`,
   etc.) wins absolutely.
2. Otherwise, the `[tool.ty.analysis.names-to-types]` entry wins.
3. Otherwise, the type checker's normal inference applies (literal type for
   assignments, `Unknown` for unannotated parameters, declared attribute type
   for attribute access).

For attribute access specifically, rule (2) takes precedence over the type
that would normally come from the receiver's declared attributes — unless the
receiver's class is foreign, in which case the mapping steps aside entirely.

## What the mapping does not apply to

- Attributes of a class from outside the project (see rule 4):
  `[tool.ty.analysis.attribute-types]` covers those, keyed by class.
- `*args` and `**kwargs` parameters: the parameter name there refers to a
  tuple / dict at runtime, not a single value of the mapped type.
- Names introduced by `for x in ...`, `with ... as x`, `except ... as x`,
  comprehensions, walrus expressions, and pattern matching. (Future work — the
  current implementation only hooks regular assignments and parameter
  bindings.)
- Vendored or third-party files: the mapping only affects source files that
  are part of the configured ty project.

## Examples

### Override a framework stub

```toml
[tool.ty.analysis.names-to-types]
user = "mypkg.User"
```

```py
# views.py — `request` has no annotation; its type is unknown.
def view(request):
    reveal_type(request.user)        # mypkg.User
    reveal_type(request.user.name)   # str (assuming User.name: str)
```

### Code-level annotation wins

```toml
[tool.ty.analysis.names-to-types]
foo = "builtins.int"
```

```py
foo: str = "hello"   # explicit annotation wins
foo = 1              # error: invalid-assignment (str is declared)
```

## Implementation notes

- The mapping is held in
  [`ty_python_semantic::AnalysisSettings::names_to_types`] as a
  `NamesToTypesMap`. The raw TOML values are deserialized into a
  `NamesToTypes` wrapper in `ty_project::metadata::options` and converted to
  the `NamesToTypesMap` form in `AnalysisOptions::to_settings`.
- The mapping is fetched per file via `db.analysis_settings(file)` so the
  standard `[[tool.ty.overrides]]` mechanism can vary it for specific globs
  without re-walking the filesystem.
- The type resolver splits the dotted name into `<module>.<symbol>`, resolves
  the module via `ty_module_resolver::resolve_module`, looks up the symbol
  with `imported_symbol`, and calls `to_instance` on the class.
- Assignment and parameter integration lives in
  `crates/ty_python_semantic/src/types/infer/builder.rs`:
  `TypeInferenceBuilder::add_binding` adds an `implicit_declared` flag that
  widens the bound type to the declared type. Parameter signatures get the
  same fallback in `Parameter::from_node_and_kind` so the implicit type is
  visible at call sites.
- Attribute integration is in `TypeInferenceBuilder::infer_attribute_load`:
  after the normal lookup, the mapping replaces the result if there is an
  entry for the attribute name and
  `names_to_types_applies_to_receiver` accepts the receiver (it walks unions
  and intersections, and vetoes only a class whose file is not first-party).

## Tests

See `crates/ty_python_semantic/resources/mdtest/names_to_types.md` for the
authoritative test suite. Every documented behavior in this spec has a
corresponding mdtest.
