ExpressionEvaluator has a set of options that can modify the way the evaluator works. Here is the list :

# OptionCaseSensitiveEvaluationActive

**Type** : `Boolean`
**Default value** : `true`

**When true** :
The code evaluation is case sensitive : 

*Example* : 
```c#
// Works not
abs(-1) + SIN(3 * pi) - cOS(2 * pI)
// Must be written as this
Abs(-1) + Sin(3 * Pi) - Cos(2 * Pi)
```

**When false** :
The code evaluation is case insensitive : 

*Example* : 
```c#
// Works
abs(-1) + SIN(3 * pi) - cOS(2 * pI)
```

# OptionFluidPrefixingActive

**Type** : `Boolean`
**Default value** : `true`

**When true** :
Allow to prefix void methods with `Fluid` or `Fluent` : 

*Example* : 
```c#
// Works return 3
List("hello", "bye").FluidAdd("test").Count
```

**When false** :
Disable the functionality :

*Example* : 
```c#
// Generate an exception
List("hello", "bye").FluidAdd("test").Count
```

**See**
[Go fluid with a simple methods prefixing convention](./Variables-and-Functions#go-fluid-with-a-simple-methods-prefixing-convention)

# OptionNewKeywordEvaluationActive
**Type** : `Boolean`
**Default value** : `true`

**When true** :
Allow to create objects with the [`new` keyword](./Operators-and-Keywords#standard-operators) : 

*Example* : 
```c#
// Works
new MyObject()
```

**When false** :
`new` as a keyword is forbidden

*Example* : 
```c#
// Generate an exception
new MyObject()
```

# OptionNewFunctionEvaluationActive
**Type** : `Boolean`
**Default value** : `true`

**When true** :
Allow to create objects with the standard [`new()` function](./Variables-and-Functions#standard-functions) : 

*Example* : 
```c#
// Works
new(typeof(MyObject))
```

**When false** :
`new` as a standard function is forbidden

*Example* : 
```c#
// Generate an exception
new(typeof(MyObject))
```