# The Java® Language Specification

## [1. Introduction](https://docs.oracle.com/javase/specs/jls/se21/html/jls-1.html)
## [2. Grammars](https://docs.oracle.com/javase/specs/jls/se21/html/jls-2.html)
## [3. Lexical Structure](https://docs.oracle.com/javase/specs/jls/se21/html/jls-3.html)
## [4. Types, Values, and Variables](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html)
## [5. Conversions and Contexts](https://docs.oracle.com/javase/specs/jls/se21/html/jls-5.html)
## [6. Names](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html)
## [7. Packages and Modules](https://docs.oracle.com/javase/specs/jls/se21/html/jls-7.html)
## [8. Classes](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html)

## [9. Interfaces](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html)

### [9.3. Field (Constant) Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.3)

> Every field declaration in the body of an interface declaration is implicitly `public`, `static`, and `final`. It is permitted to redundantly specify any or all of these modifiers for such fields.

### [9.4. Method Declarations](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.4)

> A method in the body of an interface declaration may be declared `public` or `private` ([§6.6](https://docs.oracle.com/javase/specs/jls/se21/html/jls-6.html#jls-6.6)). If no access modifier is given, the method is implicitly `public`. It is permitted, but discouraged as a matter of style, to redundantly specify the `public` modifier for a method declaration in an interface declaration.

> An interface method lacking a `private`, `default`, or `static` modifier is implicitly `abstract`. Its body is represented by a semicolon, not a block. It is permitted, but discouraged as a matter of style, to redundantly specify the `abstract` modifier for such a method declaration.

## [10. Arrays](https://docs.oracle.com/javase/specs/jls/se21/html/jls-10.html)
## [11. Exceptions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html)
## [12. Execution](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html)
## [13. Binary Compatibility](https://docs.oracle.com/javase/specs/jls/se21/html/jls-13.html)
## [14. Blocks, Statements, and Patterns](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html)
## [15. Expressions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html)
## [16. Definite Assignment](https://docs.oracle.com/javase/specs/jls/se21/html/jls-16.html)
## [17. Threads and Locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
## [18. Type Inference](https://docs.oracle.com/javase/specs/jls/se21/html/jls-18.html)
## [19. Syntax](https://docs.oracle.com/javase/specs/jls/se21/html/jls-19.html)
## [A. Limited License Grant](https://docs.oracle.com/javase/specs/jls/se21/html/spec-license.html)