# Style Guide

_Note: This wasn't always followed, but any new code should do this._

## General
* Indentation - 2 spaces
* Line Length - 80 characters
* Tab characters - not used to format code
* Encoding - UTF-8 with LF as line terminator (Windows system must be configured to not use CR/LF)


## Naming
* variables and functions - lowerCamelCase
* constructor like functions - UpperCamelCase
* constants - ALL_UPPER_CASE_WITH_UNDERSCORES

## Braces
* Always use braces and put them on same line even for single line control statements

```javascript
if (someVar) {
  return true;
} else {
  return null;
}
```
## Semicolon

Semicolons must be always added as statement terminators.

## White Space
* Space after control statements (if, else, while, for, ...)

```javascript
if (someVar) {
```

## Equalities
* Use only strict equalities (and inequalities) in control statements, e.g.

```javascript
if (someVar === conditionA) {
  return true;
} else if (someVar !== conditionB) {
  return false;
}
```

## Classes
The standard way of creating classes in Shumway is the following. Please note that by class we mean an object that is class-like. Also, note the naming of all anonymous functions.

```javascript
var ClassName = (function () {
  function constructor(...) {
    ...
  }

  constructor.prototype = {
    functionName: function functionName(...) {
      ...
    }
  };

  return constructor;
})();
```

## Error Handling / Assertions
* Use the available error handling functions:
```javascript
unexpected("..");
notImplemented("..");
```
* Guard assertions using:
```javascript
release || assert(condition, "...");
```