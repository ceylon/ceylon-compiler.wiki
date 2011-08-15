## M1:
Expressions, basic procedural code, basic object orientation, basic
generics including (co|contra)variance, validation of definite
assignment/initialization and definite return.

### Declarations:
* classes **[done|done]**
* interfaces (except concrete members) **[done|done]**
* methods with blocks (no higher-order methods) **[done|done]**
* simple attributes + locals with specifiers **[done|done]**
* attribute getters/setters with blocks **[done|done]**
* anonymous classes ("object" declaration) [**done**|todo]
* inheritance ("satisfies" and "extends") **[done|done]**
* "abstract" classes **[done|done]**
* "formal" members **[done|done]**
* method / attribute refinement ("default", "actual") **[done|done]**
* class and interface aliases [**done**|small bug]

##### Toplevel declarations
* toplevel interfaces **[done|done]**
* toplevel classes **[done|done]**
* toplevel methods **[done|done]**
* toplevel simple attributes **[done|done]**
* toplevel getters **[done|done]**
* toplevel anonymous classes **[done|done]**

##### Member declarations
* member methods **[done|done]**
* member simple attributes **[done|done]**
* member getters/setters **[done|done]**
* member anonymous classes [**done**|todo]

##### Block-local declarations
* locals **[done|done]**
* block-nested methods (closures) **[done|done]**
* block-nested getters/setters [**done**|bug]
* block-nested classes [**done**|needs tests]
* block-nested anonymous classes [**done**|todo]

### Statements:
* expression statements **[done|done]**
* specification statements **[done|done]**
* control structures except "try/catch/finally" and "switch/case" **[done|done]**
* "if (exists ... )" **[done|done]**
* "if (nonempty ... )" [**done**|bug]
* "if (is ...)" **[done|done]**
* "try/catch/finally" (no resource) [**done**|todo]

### Generics:
* generic types **[done|done]**
* generic methods [**done**|needs tests]
* covariance / contravariance ("in"/"out") **[done|done]**
* upper bounds [**done**|needs tests]
* type argument inference **[done]**

### Expressions:
* literals (except single-quoted strings) **[done|done]**
* string templates (interpolation) [**done**|todo]
* self references ("this", "super") **[done|done]**
* attribute evaluation/assignment **[done|done]**
* operators (most of them) [**done**|todo]
* parenthesized expressions [**done**|?]
* method invocation (except callable arguments) **[done|done]**
* instantiation **[done|done]**
* sequence instantiation "{ x, z, y}" **[done|done]**
* positional argument lists **[done|done]**
* named argument lists (no object/method/getter args) [**done**|todo]
* invocations with type arguments [**done**|todo]
* assignment [**done**|todo]
* numeric widening?? [**done**|todo]

### Misc:
* union types "A|B" [**done**|needs tests]
* type name abbreviations "T[]" and "T?" **[done]**
* type inference with "function" and "value" **[done]**
* imports [**done**|todo]
* initialization/declaration section rules **[done]**
* definite assignment/initialization rules **[done]**
* definite return rules **[done]**
* methods/attributes with named arguments **[done]**
* "shared" members + visibility rules **[done]**
* erasure of Void/Object/Nothing/Equality/IdentifiableObject [partly]
* optimization of primitives with auto(un)boxing [partly]
* optimization of locals in class initializer **[done]**
* sequenced (varargs) parameters [**done**|todo]
* capture of "variable" locals ?? [**done**|todo]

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
* cases ("of" clause)
* introductions ("adapts" clause) ??

### Generics:
* sequenced type parameters
* enumerated bounds ??

### Statements:
* "switch/case"
* "try" with resource

### Expressions:
* Method references
* object/method/getter args in named argument lists

### Misc:
* defaulted parameters ??
* exhaustive case lists

### Types:
* most of "ceylon.language" (no metamodel)

## M3:
Annotations, member classes, type aliases, advanced generics,
metamodel, interception.

### Declarations:
* annotations
* member classes

### Generics:
* reified generics
* lower bounds
* initialization parameter specification

### Statements:
* "if (satisfies ...)"

### Expressions:
* outer instance references ("outer")
* inline callable arguments ??
* metamodel references

### Misc:
* annotation constraints
* interception for methods, attributes, and classes

### Types:
* metamodel
* control expressions?
* collections module?