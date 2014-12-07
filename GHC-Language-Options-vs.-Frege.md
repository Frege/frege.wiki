This document discusses
[GHC language options](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/ghc-language-features.html#options-language)
that correspond to Frege features.

### [Hierarchical Modules](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html)

Frege module names map to class names of the underlying platform (i.e. JVM). Thus, they are hierarchical by nature. Modules with simple names cannot get imported from modules with qualified names due to restrictions of the JVM.

### [Pattern guards](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html)

Pattern guards are part of Haskell 2010 and as such are no GHC extension anymore, though they are still listed on the linked page. They're fully supported in Frege.

### [Rebindable Syntax](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html)

Negation, e.g. `-(f x)`, means `negate (f x)`  and whatever `negate` is in scope will be used.

**do** notation is translated using whatever functions `(>>=)`, `(>>)` and `fail` are in scope.

Right operator sections, e.g. `(`\``op`\`` v)` are translated to `flip (op) (v)` using whatever `flip` function is in scope.

### [Postfix Operators](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html)

Left operator sections, e.g.  `(v` \``op`\``)` are translated to `(op) (v)`. This is also allowed on the left hand side of function definitions:

    (x³) =  x^3 

Remember that applications of such a function must always occur in the form of a section or in prefix form, as the operator is syntactically still treated as a binary one.






