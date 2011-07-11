List of things to do.

# M1

## Update model loader with latest compiler features

Specifically we need to be able to handle:

- Toplevel methods
- Toplevel object declarations
- Class attributes
- Class object declarations
- Erased types
- Type parameter bounds (including erased bounds)

Note that we will need model loader tests for all these, and for any missing feature that is already implemented in the compiler generation.

This task will also imply adding the proper model annotations to the compiler generation since they need to be done in sync.

## Missing operators

- Logical operators (and assignment of)
- Bitwise operators (and assignment of)

We also need to make sure that the others are all tested and implemented.

## Toplevel object declarations

This might or might not be implemented yet. Check and test.

## Nested getters/setters

Those are getters/setters as local variables. They can appear in the constructor (if the variable is not captured) or in methods. Make sure we have tests and implement them if not already done.

## Generic methods

This should already be handled in the model loader, but perhaps not in the compiler generation. Add support for method type parameters.

## String templates

Add support and tests.

## Named argument lists

Add simplistic support without binary compatibility, by dropping default values and calling the method with the proper order of parameters as defined during compilation.

## Varargs

Support varargs parameters in methods and initialiser. Same sort of implementation as in Java, by making an array out of them on call-site.

Note: is this binary-compatible in Java? i.e.: given Foo.bar(Object...), should a call like Foo.bar(1,2,3) still work after Foo.bar has changed into Foo.bar(Object, Object, Object...) ?

## Object methods erasure

- We need to replace any call to Object.hash and Object.string attributes into method calls Object.hashCode() and Object.toString().
- We need to replace any Object.hash and Object.string overriding into methods Object.hashCode() and Object.toString().
- We need to replace any Ceylon method definition named hashCode and toString into $hashCode and $toString.
- We need to replace any call to *.hashCode(...) and *.toString(...) into *.$hashCode(...) and *.$toString(...).

# M2

