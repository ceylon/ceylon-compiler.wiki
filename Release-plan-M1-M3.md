## M1:
Expressions, basic procedural code, basic object orientation, basic
generics including (co|contra)variance, validation of definite
assignment/initialization and definite return.

### Declarations:
* classes **[done|done]**
* interfaces (except concrete members) **[done]**
* methods with blocks (no higher-order methods) **[done]**
* simple attributes + locals with specifiers **[done]**
* attribute getters/setters with blocks **[done]**
* anonymous classes ("object" declaration) [**done**|todo]
* inheritance ("satisfies" and "extends") **[done]**
* "abstract" classes **[done]**
* "formal" members **[done]**
* method / attribute refinement ("default", "actual") **[done]**
* class and interface aliases [**done**|small bug]

##### Toplevel declarations
* toplevel interfaces **[done]**
* toplevel classes **[done]**
* toplevel methods **[done]**
* toplevel simple attributes **[done]**
* toplevel getters **[done]**
* toplevel anonymous classes **[done]**

##### Member declarations
* member methods **[done]**
* member simple attributes **[done]**
* member getters/setters **[done]**
* member anonymous classes [**done**|todo]

##### Block-local declarations
* locals **[done|done]**
* block-nested methods (closures) **[done]**
* block-nested getters/setters [**done**|bug]
* block-nested classes [**done**|needs tests]
* block-nested anonymous classes [**done**|todo]

### Statements:
* expression statements **[done]**
* specification statements **[done]**
* control structures except "try/catch/finally" and "switch/case" **[done]**
* "if (exists ... )" **[done]**
* "if (nonempty ... )" [**done**|bug]
* "if (is ...)" **[done]**
* "try/catch/finally" (no resource) [**done**|todo]

### Generics:
* generic types **[done]**
* generic methods [**done**|needs tests]
* covariance / contravariance ("in"/"out") **[done]**
* upper bounds [**done**|needs tests]
* type argument inference **[done]**

### Expressions:
* literals (except single-quoted strings) **[done]**
* string templates (interpolation) **[done]**
* self references ("this", "super") **[done]**
* attribute evaluation/assignment **[done]**
* operators (all of them except slots and those that depend on Gettable/Callable) [**done**|todo]
* parenthesized expressions [**done**|?]
* method invocation (except callable arguments) **[done]**
* instantiation **[done|done]**
* sequence instantiation "{ x, z, y}" **[done]**
* positional argument lists **[done]**
* named argument lists (no object/method/getter args) **[done]**
* invocations with type arguments [**done**|todo]
* assignment **[done]**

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
* sequenced (varargs) parameters **[done]**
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
* numeric widening [**done**|todo]
* slot operators

### Misc:
* defaulted parameters ??
* exhaustive case lists

### Types:
* slots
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