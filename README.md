
## <a name="unused-parameter"></a>Unused parameter

 **Remove unused parameters from function declarations.**  
This inspection reports functions without body or methods that are called in other method bodies but don't have a return value. 
Function definitions with unused parameters may lead to confusion because the IDE does not warn about missing required types for each function call and can result in compilation errors if this code is used.


```kotlin
// WRONG: Function without any body or return value, so it won't be called anywhere.
fun foo(x: String) { }

fun bar(x: Int, y: String = "hello") {}  // Missing parameter type for x and the default value for y are marked as unused here
```
<?xml version="1.0" encoding="UTF-8"?>

<!-- language: lang-java -->
