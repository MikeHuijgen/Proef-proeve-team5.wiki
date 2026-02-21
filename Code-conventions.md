code conventions
Within this page we write our code convention to make sure that the code is clean and readable.

## Variables
| type       | convention |
| ---------- | ---------- |
| Private    | Camelcase and the varaible always starts with an underscore. Example: _speedValue|
| [SerializedField] private | Camelcase without the underscore. Example: turnSpeed|
| Public     | We write publuc varaibales with Pascalcase. Example: MyVariable|
| Protected  | Between words you need to use `_`. Example: my_protected_variable|   

#### private example:
```c#
private float _exampleVariable;
```   

## Classes & structs
| type       | convention |
| ---------- | ---------- |
| Classes    | It has to say what the class is doing. So not random names, but names like InputHandler, Timer or Checkpoint system|
| Base classes | When you want to create a class that acts als the base class for inheritance the class always have to start with the word `Base`. Also the class always have to be abstract as we never want a base class instantiated in the scene.| 
| Structs    | Structs use the same rules as classes|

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
