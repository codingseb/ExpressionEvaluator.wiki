ExpressionEvaluator can already do some fun things, but it could do more.
Here is just a small list of ideas and todo stuff (maybe some will never be done, But it's a place to keep track of ideas). It's a kind of not dated roadmap.

### More customization
- [ ] Custom operators (see [#27](../issues/27))
  - [ ] On the fly operators
  - [ ] Operators Dictionary easy customisation 
  - [ ] Add a way to allow aliases for existing operators like `Or, And`
  - [ ] Add a way to add some custom operators and corresponding implementations
  - [ ] Flexible length of the operators
  - [ ] Types : multiple operands vs Single operands (Maybe start with only 2 operands operators)
  - [ ] Take care of operators precedences (priorities)
- [ ] Add generic types in `VariableEvaluationEventArg` and `FunctionEvaluationEventArg` for on the fly evaluations (A list of types when using `<>`)
- [ ] On the fly static methods and/or property
- [ ] Better onthe fly events priorities management with other evaluations (By adding 2 Pre events See [#35](../issues/35))
- [ ] On the fly parsing (event with current expression,ref parsing position and the stack)
### More C# like things support
- [ ] Manage Tuples
- [ ] Add `nameof` keyword
- [ ] Manage `ref` method args
- [ ] Manage `in` method args
- [ ] Manage `out` method args
- [ ] Manage `params` methods args
- [ ] Subscribe to event
- [ ] Manage `switch case`
- [ ] Add an optional `var` keyword for variables init. (Better for copy paste with C# code)
### Optimization and/or doing things better
- [ ] Speed up evaluations
  - [ ] Caching things and consider using expression tree or other intermediate format. ([See](https://github.com/codingseb/ExpressionEvaluator/commit/9c4f2c610b8f194eccb543a3f9415883742a0153#r33166390))
  - [ ] Manage inline namespaces faster
  - [ ] Option for caching namespace resolution
  - [ ] Option for caching type resolution
  - [ ] Manage object creation faster (Actually use Activator.CreateInstance very flexible but very slow) 
- [ ] Better variables management
  - [ ] Typed variables or optionally use `var` keyword
  - [ ] declare struct and valuetypes without new keyword
  - [ ] variables scoped to blocks
- [ ] Find a way to manage extentions methods without the need to declaring the static type and withoutbeeing too slow
- [ ] Line and (position) in script exceptions
- [ ] More self explained exceptions
### Other
- [ ] Return a `Func<>` or an `Action<>`
- [ ] Validate code before evaluate

***

### Done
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