ExpressionEvaluator can already do some fun things, but it could do more.
Here is just a small list of ideas and todo stuff (maybe some will never be done, But it's a place to keep track of ideas). It's a kind of not dated roadmap.

### More customization
-  [ ] Customization of the script evaluation part
### More C# like things support
- [ ] Manage Tuples
- [ ] Add `nameof` keyword
- [ ] Subscribe to event
- [ ] Manage `switch case`
### Optimization and/or doing things better
- [ ] Speed up evaluations
  - [ ] Caching things and consider using expression tree or other intermediate format. ([See](https://github.com/codingseb/ExpressionEvaluator/commit/9c4f2c610b8f194eccb543a3f9415883742a0153#r33166390))
  - [ ] ~~Caching Properties delegates (Do not improve perfs significantly)~~
- [ ] Better variables management
  - [ ] Declare struct and valuetypes without new keyword
  - [ ] Scope variables to code blocks (add an option for retrocompatibility)
- [ ] Line and (position) in script exceptions
- [ ] More self explained exceptions
- [ ] Add standard syntax for method declaration (for now see issue [#72 Declare methods in scripts](https://github.com/codingseb/ExpressionEvaluator/issues/72))
### Other
- [ ] Create `Func<>` or `Action<>`
- [ ] Return a `Func<>` or an `Action<>`
- [ ] Validate code before evaluate (Hard to do without evaluating things)

***

### Done
- [x] ~~Manage `ref` method args (see [#83](../issues/83))~~
- [x] ~~Manage `in` method args (see [#83](../issues/83))~~
- [x] ~~Manage `out` method args (see [#83](../issues/83))~~
- [x] ~~Manage `params` methods args (see [#83](../issues/83))~~
- [x] ~~Add a `Context` object in addition to `Variables` Dictionary to allow direct access to it's methods, fields and properties~~
- [x] ~~Manage `List<>.ForEach`~~
- [x] ~~Transform an internal lambda to `Action<>` or `Func<>` when needed (To allow writing `List<>.ForEach(x => {})`)~~
- [x] ~~Typed variables (In version 1.4.3.0 See [Declare and init variables in scripts](./Variables-and-Functions#declare-and-init-variables-in-scripts)~~
- [x] ~~Generic types inference (Optimistic way to inferate. Only looking backward for generics in the stack)~~
- [x] ~~Add an optional `var` keyword for variables init. (Better for copy paste with C# code)~~
- [x] ~~Manage structs assignation~~
- [x] ~~Option to force integer eval as double~~
- [x] ~~Manage numbers decimal separator and functions arguments separators~~
- [x] ~~Manage `sizeof` keyword~~
- [x] ~~Binary numbers~~
- [x] ~~Hexadecimal numbers~~
- [x] ~~`++` and `--` as prefix operators~~
- [x] ~~Dictionary initializers~~
- [x] ~~Collection initializers~~
- [x] ~~Objects initializers~~
- [x] ~~`throw` and `try catch` exception~~
- [x] ~~Manage `ExpendoObject`~~
- [x] ~~Manage calling of Action and Func delegates~~
- [x] ~~Manage `++` and `--` for indexing~~
- [x] ~~Manage assignation to indexer~~
- [x] ~~Manage `do while`~~
- [x] ~~Properties set assignation~~
- [x] ~~Manage `foreach`~~
- [x] ~~Manage `continue` keyword~~
- [x] ~~Manage `break` keyword~~
- [x] ~~Manage blocks in lambda body~~
- [x] ~~Manage `return` keyword~~
- [x] ~~Manage comments `//` and `/* */`~~
- [x] ~~Manage `Evaluate<type>(calc)`~~
- [x] ~~Manage chars~~
- [x] ~~On the fly properties and methods evaluation~~
- [x] ~~Manage Generic functions and types with `<>`~~
- [x] ~~Manage `?:` operator~~
- [x] ~~Manage `new` Keyword~~
- [x] ~~Manage multi line mode with `;? and `=` `++`...~~
- [x] ~~Manage blocks like `if for while`...~~

**Optimization and/or doing things better**
- [ ] Speed up evaluations
  - [x] ~~Manage inline namespaces faster~~
  - [x] ~~Option for caching namespace resolution~~
  - [x] ~~Option for caching type resolution~~
  - [x] [Kept as this] Manage object creation faster (Activator.CreateInstance finally not so slow comparing to others strategy) 

**More customization**
- [x] ~~Custom operators (see [#27](../issues/27) and [Advanced Customization and Hacking](./Advanced-Customization-and-Hacking))~~
  - [x] ~~On the fly operators~~
  - [x] ~~Operators Dictionary easy customisation~~
  - [x] ~~Add a way to allow aliases for existing operators like `Or, And`~~
  - [x] ~~Add a way to add some custom operators and corresponding implementations~~
  - [x] ~~Flexible length of the operators~~
  - [x] ~~Types : multiple operands vs Single operands (Maybe start with only 2 operands operators)~~
  - [x] ~~Take care of operators precedences (priorities)~~
- [x] ~~Add generic types in `VariableEvaluationEventArg` and `FunctionEvaluationEventArg` for on the fly evaluations (A list of types when using `<>`)~~
- [x] ~~On the fly static methods and/or property~~
- [x] ~~Better onthe fly events priorities management with other evaluations (By adding 2 Pre events See [#35](../issues/35))~~
- [x] ~~On the fly parsing (event with current expression,ref parsing position and the stack)~~

**Will not (or can not) be done for now**
- [ ] ~~Find a way to manage extensions methods without the need to declaring the static type and without beeing too slow~~ (snippet to add all extensions class provided [here](https://github.com/codingseb/ExpressionEvaluator/wiki/Variables-and-Functions#extension-methods))