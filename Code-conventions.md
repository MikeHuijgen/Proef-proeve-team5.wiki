## Variables 

### [SerializedField] private
For this field we use normal `camelCase`.

```c#
[SerializedField] private float variable;
```

### Private 
For the private field we use `camelCase` and the name starts with `_`.

```c#
private float _variable;
``` 

### Public 
For the public field we use `PascalCase`.

```c#
public float Variable;
```  

### Protected
For the protected field we use `_` between every word.  

```c#
protected float my_variable;
```  

## Classes & structs
| type       | convention |
| ---------- | ---------- |
| Classes    | It has to say what the class is doing. So not random names, but names like InputHandler, Timer or Checkpoint system|
| Base classes | When you want to create a class that acts als the base class for inheritance the class always have to start with the word `Base`. Also the class always have to be abstract as we never want a base class instantiated in the scene.| 
| Structs    | Structs use the same rules as classes|

### Classes
Classes are always writen in `PascalCase`. Also the name need to explain the class and what it does.

```c#
private class MyClass()
{

}
```

### Structs
Structs just like classes they are always writen in `PascalCase`. 

```c#
private struct MyStruct()
{

}
```

## Events
| type       | convention |
| ---------- | ---------- |
| Any        | Pascalcase and always start with On. Example: OnEvent()|

## Scopes

Scopes are defined by using the [Allman brace](https://en.wikipedia.org/wiki/Indentation_style#Allman_style). If a scope only has one line we don't use the brace, but we put the line of code after the scope.

Normal scope with allman brace:

#### Example:
```c#
If(true)
{
   Var newVariable = oldVariable;
   DoSomething(newVariable);
}
```

Scope without the allman brace:

#### Example:
```c#
If(true) DoSomethingElse();
```
