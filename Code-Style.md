Before writing any chunk of code we recommend to read this document to understand code style which we use in the development of the project. This document is not a strict set of rules, it is just a guide for development.

## C++ Standard Version
We target `C++14`??? As stated in README.md file under Requirements section we need `C++11`.

## Line Length
Recommended line length is 150 symbols. Most of the code in the library is written with such line length.

## Naming
We do not use Hungarian style of variables or function naming.

## Indentation
Use spaces, not tabs. Tabs should only appear in files that require them for semantic meaning, like Makefiles.
The indent size is 4 spaces.

## Conditionals
```
if (condition) // seems valid as it's a boolean
    doIt();

if (!ptr) // tricky but probably acceptable
    return;

if (!count) // not allowed for integers
    return;
```
or
```
if (condition == true) // good but redundant
    doIt();

if (ptr == nullptr) // valid and understandable
    return;

if (count == 0) // valid and understandable
    return;
```

## Pointers and References

## Exceptions and Error Handling

## Comments
Only one line comments are allow to make easier track of commented code.

## NULL usage
We do not encourage developers to use `NULL` macro. Instead of this we should use `nullptr`.

## static

## unnamed namespace

## auto

## File structure

## Header inclusion
