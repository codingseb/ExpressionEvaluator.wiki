From version 1.2.2 ExpressionEvaluator manage [ExpandObject]("https://msdn.microsoft.com/fr-fr/library/system.dynamic.expandoobject%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396") class.
ExpandoObject are object that can dynamically create new properties when you assign a value to it.
It is also a dictionnary of properties. In ExpressionEvaluator you can use it as a object or as a dictionnary.

Here some examples : 

```C#
myVar = new ExpandoObject();

myVar.X = 23.5;
myVar.Y = 34.8;

return myVar.X + myVar.Y;
// 58.3
```

```C#
myVar = new ExpandoObject();

myVar["Text"] = "Hello ";

return myVar["Text"] + " Bob" ;
// "Hello Bob"
```

```C#
myVar = new ExpandoObject();

myVar["Text"] = "Hello ";

return myVar.Text + " Bob" ;
// "Hello Bob"
```
```C#
myVar = new ExpandoObject();

myVar.Text = "Hello ";

return myVar["Text"] + " Bob" ;
// "Hello Bob"
```
```C#
obj = new ExpandoObject();

obj.Add = (x, y) => 
{
    text = "The result is : ";
    return text + (x+y).ToString();
};

return obj.Add(3, 4);
// "The result is : 7"
```