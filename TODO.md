List of things to do.

# M1

## Update model loader with latest compiler features

Specifically we need to be able to handle:

- <del>Toplevel methods</del>
- <del>Toplevel attributes</del>
- Toplevel object declarations
- <del>Class attributes</del>
- Class object declarations
- Erased types
- Type parameter bounds (including erased bounds)

Note that we will need model loader tests for all these, and for any missing feature that is already implemented in the compiler generation.

This task will also imply adding the proper model annotations to the compiler generation since they need to be done in sync.

## Change the for loop implementation

The current implementation of the for loop for this Ceylon code:

    for(Integer j in seq){
        break;
    }

Yields this:

    boolean $ceylontmp2 = true;
    .ceylon.language.Iterator<Integer> $j$iter$3 = seq.iterator();
    while ($j$iter$3.getHead() != null) {
        final Integer j = $j$iter$3.getHead();
        $ceylontmp2 = false;
        break;
        $j$iter$3 = $j$iter$3.getTail();
    }

Which is a problem because we don't know what the loop's block might be so we can generate dead code like that, which doesn't pass the compiler.

Here is an alternative implementation we should do to fix this issue:

    boolean $ceylontmp2 = true;
    for (.ceylon.language.Iterator<Integer> $j$iter$3 = seq.iterator();
        $j$iter$3.getHead() != null; 
        $j$iter$3 = $j$iter$3.getTail()) {
        final Integer j = $j$iter$3.getHead();
        $ceylontmp2 = false;
        break;
    }

## Missing operators

Note: good candidate for new contributors

- Bitwise operators (and assignment of) (Actually we could live without these in M1, we even need to figure out whether we can implement them in M1 without additional runtime classes)

We also need to make sure that the others are all tested and implemented.

## try/catch/finally

- Implement ceylon.language.Usable and ceylon.language.Exception in the runtime
- Figure out how to deal with Ceylon exceptions (Ask Gavin). They have to be of type ceylon.language.Exception, we will need to do erasure to java.lang.RuntimeException.
- Also figure out how to catch exceptions thrown from Java code. Since Ceylon doesn't have checked exceptions there is currently no support to know that you must catch exceptions when invoking a Java method that throws.

## Toplevel object declarations

Should be working now. Check and test.

## Nested getters/setters

Note: good candidate for new contributors

Those are getters/setters as local variables. They can appear in the constructor (if the variable is not captured) or in methods. Make sure we have tests and implement them if not already done.

## Generic methods

This should already be handled in the model loader, but perhaps not in the compiler generation. Add support for method type parameters.

## String templates

Add support and tests.

## Named argument lists

Note: good candidate for new contributors

Add simplistic support without binary compatibility, by dropping default values and calling the method with the proper order of parameters as defined during compilation.

    public abstract class NamedArgumentCall<X> {
        protected final X instance;
        public NamedArgumentCall(final X instance, Object... args) {
            this.instance = instance;
        }
    }

    // Ceylon
    Float z = calcFoo().bar{x = "hello"; y = 10;};

    // Java
    Float z = new NamedArgumentCall<Foo>(calcFoo(), "hello", 10) {
        final Float bar() {
            return instance.bar((String) args[0], (Integer) args[1]);
        }
    }.bar();

My (Tako's) slightly different suggestion:

    // Create this class in ceylon.language (probably needs entry in SymTab as well)
    public abstract class NamedArgumentCall<R,X> {
        protected final X instance;
        public NamedArgumentCall(final X instance, Object... args) {
            this.instance = instance;
        }
        public abstract R call();
    }

    // Ceylon
    Float z = calcFoo().bar{x = "hello"; y = 10;};

    // Java
    Float z = new NamedArgumentCall<Float, Foo>(calcFoo(), "hello", 10) {
        final Float call() {
            return instance.bar((String) args[0], (Integer) args[1]);
        }
    }.call();


## Varargs

Support varargs parameters in methods and initialiser. Same sort of implementation as in Java, by making an array out of them on call-site.

Note: is this binary-compatible in Java? i.e.: given Foo.bar(Object...), should a call like Foo.bar(1,2,3) still work after Foo.bar has changed into Foo.bar(Object, Object, Object...) ?

## Object methods erasure

- We need to replace any call to Object.hash and Object.string attributes into method calls Object.hashCode() and Object.toString().
- We need to replace any Object.hash and Object.string overriding into methods Object.hashCode() and Object.toString().
- We need to replace any Ceylon method definition named hashCode and toString into $hashCode and $toString.
- We need to replace any call to *.hashCode(...) and *.toString(...) into *.$hashCode(...) and *.$toString(...).

## Replace our tools with sh/bat-based scripts

Sergej is going to take this.

We have three tools in bin/{ceylon,ceylonc,ceylond} which are written in Python and need to be rewritten in shell script (standard /bin/sh for Unices) and batch file (for Windows).

## Make ./bin/ceylon more user-friendly

Note: good for new contributors.

It should support no parameters and -help parameters rather than the ugly exceptions it now throws.

## Produce/consume archives instead of .class files

See how javac can produce ceylon archives instead of .class files. This would solve our case-sensitivity issues on Windows and OSX.

## Polish

- Finish the refactoring of having only one function to do the type checking phases. Turns out we need to remove the parsing function from the TypeChecker constructor (Stef).
- Report typechecking errors using javac's system. This requires adding some localisation entries somewhere and using those keys otherwise we can't use javac's Log system.
- Make sure the compiler can automatically add new ceylon files to compile if it has them. It does for Java, not sure it works for Ceylon.
- Because Eclipse insists on copying .ceylon files to the build folder, we need to make sure the compiler doesn't barf on that, because currently it does and that's not cool and the message is less than clear.

# M2

## Concrete interface members

There are several ways we can do this. The easiest being that each interface "A" with concrete methods "ret foo(params)" produces a "$$AImpl" Java class with methods "static ret foo(A that, params)", and any implementing class of "A" will have the following placeholder generated:

    ret foo(params){
      return $$AImpl.foo(this, params);
    }

This should work if in the body of the interface method we replace any unqualified (or "this" qualified) call to interface method/attributes "foo" into "that.foo".

Note: we can't do "super" qualified calls in concrete interface methods so this method should just work.

Note: there are more optimal implementations possible with Java 7 invokedynamic but not sure we need to investigate those at this point since this would work.

## Named parameter invocation and default parameters

Non-binary-compatible named-param invocation is already done in M1. 

### Simple approach

    // ceylon method decl
    void xy(X x, Y y) {}

    // java method decl
    void xy(X x, Y y) {}
    abstract class xy {
        abstract X getX();
        abstract Y getY();
        final void call() { xy(getX(), getY()); }
    }

    // ceylon call site
    foo.xy{ x = X("foo"), y = Y("bar")};

    // java call site
    foo.new xy() {
        final X x = new X("foo");
        final Y y = new Y("bar");
        final X getX() { return x; }
        final Y getY() { return y; }
     }.call();

### Invokedynamic approach

We should make named-invocation calls invokedynamic calls, which would be resolved by the method resolver at runtime into the proper calling order and get the benefit that any subsequent call would be optimised and run without the proxying.

Not sure yet if that solution also works with default values, but perhaps it does if we can bypass visibility checks at runtime in the proxy and replacing missing values with the default expressions applied to the target callee object.

Note: this requires:

- invokedynamic to really be implemented in the compiler
- to mark such named-invocation calls somehow so that they can be turned into the proper invokedynamic call by the bytecode generator
- to implement the runtime proxy
- a Java 7 VM

### Other solutions

We should look at other languages that have this feature on the JVM, how they implement it. We might be missing much simpler solutions.