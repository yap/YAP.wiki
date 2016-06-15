We use [Doxygen](http://www.stack.nl/~dimitri/doxygen/) to document our code. An _usually-not-up-to-date_ version of the documentation can be found at [this](http://yap.github.io/YAP/index.html) page.

Newer versions of Doxygen support Markdown syntax.

## Conventions used

The code has to be documented in the header files.

Doxygen sections should be introduced by triple slash and its macros prefixed with a backslash (instead of the _at_-character `@`) as in:
```cpp
/// brief description
/// \param a the parameter
/// \return whatever it returns
int foo(double a);
```
The following is ___wrong___:
```cpp
/**
 * brief description
 * @param a the parameter
 */
int foo(double a);
```

Template parameters should be described via the `\tparam` macro instead of `\param` as in:
```cpp
/// power two of a number
/// \tparam a the number
/// \return the second power of `a`
template <typename T>
int pow2(T a)
{ return a * a; }
```

## When to document
Always.