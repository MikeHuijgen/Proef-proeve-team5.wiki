code conventions
Within this page we write our code convention to make sure that the code is clean and readable.

## Variables
| type       | convention |
| ---------- | ---------- |
| Private    | Camelcase and the varaible always starts with an underscore. Example: _speedValue|
| Public     | We write publuc varaibales with Pascalcase. Example: MyVariable|
| Protected  | Between words you need to use `_`. Example: my_protected_variable|      

## Classes & structs
| type       | convention |
| ---------- | ---------- |
| Classes    |            |
| Structs    |            |

## Events
| type       | convention |
| ---------- | ---------- |
| Any        | Pascalcase and always start with On. Example: OnEvent()|

## Scopes

Scopes are defined by using the [Allman brace](https://en.wikipedia.org/wiki/Indentation_style#Allman_style). If a scope only has one line we don't use the brace, but we put the line of code after the scope.

Normal scope with allman brace:
A
#### Example:
```cs
If(true)
{
   Var newVariable = oldVariable;
   DoSomething(newVariable);
}
```

Scope without the allman brace:

#### Example:
```cs
If(true) DoSomethingElse();
```
