## M1:
Expressions, basic procedural code, basic object orientation, basic
generics including (co|contra)variance, validation of definite
assignment/initialization and definite return.

### Declarations:
* classes **[done]**
* interfaces (except concrete members) **[done]**
* methods with blocks (no higher-order methods) **[done]**
* simple attributes + locals with specifiers **[done]**
* attribute getters/setters with blocks **[done]**
* inheritance ("satisfies" and "extends") **[done]**
* "abstract" classes **[done]**
* "formal" members **[done]**
* method / attribute refinement ("default", "actual") **[done]**
* type inference with "local" [done]
* anonymous classes ("object" declaration)

### Statements:
* expression statements
* specification statements
* all control structures except "try/catch/finally" and "switch/case"
* all control directives except "retry"
* "if (exists ... )"
* "if (is ...)"

### Generics:
* generic types
* generic methods
* covariance / contravariance ("in"/"out")
* upper bounds

### Expressions:
* literals (except single-quoted strings) **[done]**
* string templates (interpolation)
* self references ("this", "super") **[done]**
* attribute evaluation/assignment **[done]**
* method invocation (except callable arguments) **[done]**
* instantiation
* sequence instantiation "{ x, z, y}"
* operators (most of them)
* parenthesized expressions
* outer instance references ("outer")

### Misc:
* union types "A|B"
* type name abbreviations "T[]" and "T?" [done]
* imports
* sequenced (varargs) parameters ??
* initialization/declaration section rules [done]
* definite assignment/initialization rules [done]
* definite return rules [done]
* methods/attributes with named arguments [done]
* "shared" members + visibility rules ??

### Types:
* "Boolean"
* numeric types
* strings
* sequences

## M2:
Functional programming, mixin inheritance, introductions, switch/case,
and exceptions.

### Declarations:
* concrete interface members
* higher-order methods
* methods with specifiers
* nested methods (closures)
* cases ("of" clause)
* introductions ("adapts" clause) ??

### Generics:
* sequenced type parameters
* type argument inference
* enumerated bounds ??

### Statements:
* "try/catch/finally"
* "retry"
* "switch/case"

### Expressions:
* Method references

### Misc:
* defaulted parameters ??
* exhaustive case lists

### Types:
* most of "ceylon.language" (no metamodel)

## M3:
Annotations, nested/member classes, type aliases, advanced generics,
metamodel, interception.

### Declarations:
* annotations
* nested and member classes
* class and interface aliases

### Generics:
* reified generics
* lower bounds
* initialization parameter specification

### Statements:
* "if (satisfies ...)"

### Expressions:
* inline callable arguments ??
* metamodel references

### Misc:
* annotation constraints
* interception for methods, attributes, and classes

### Types:
* metamodel
* control expressions?
* collections module?