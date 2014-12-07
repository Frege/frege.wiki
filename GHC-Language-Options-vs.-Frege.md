This document discusses
[GHC language options](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/ghc-language-features.html#options-language)
that correspond to Frege features.

### [Hierarchical Modules](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html#hierarchical-modules)

Frege module names map to class names of the underlying platform (i.e. JVM). Thus, they are hierarchical by nature. 

Because classes with simple names cannot get imported from classes with qualified names due to restrictions of the JVM, the prelude module is named `frege.Prelude`.

### [Pattern guards](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html#pattern-guards)

Pattern guards are part of Haskell 2010 and as such are no GHC extension anymore, though they are still listed on the linked page. They're fully supported in Frege.

### [Rebindable Syntax](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html#rebindable-syntax)

Negation, e.g. `-(f x)`, means `negate (f x)`  and whatever `negate` is in scope will be used.

**do** notation is translated using whatever functions `(>>=)`, `(>>)` and `fail` are in scope.

Right operator sections, e.g. `(`\``op`\`` v)` are translated to `flip (op) (v)` using whatever `flip` function is in scope.

### [Postfix Operators](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html#postfix-operators)

Left operator sections, e.g.  `(v` \``op`\``)` are translated to `(op) (v)`. Unlike with GHC, this is also allowed on the left hand side of function definitions:

    (x³) =  x^3  -- legal

Remember that applications of such a postfix operator must always occur in the form of a section or in prefix form, as the operator is syntactically still treated as a binary one.

### [Record Puns](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/syntax-extns.html#record-puns)

Record puns are supported in patterns, record constructor applications and record update expressions.

### [Liberalised type synonyms](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/data-type-extensions.html#type-synonyms)

The right hand side of a type definition can be a `forall` type:

   type Discard a = forall b. Show b => a -> b -> (a, String)

Currently, a type synonym may not be applied to a `forall`  type. 
A type synonym must not occur partially applied.

### [Stand-alone deriving declarations](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/deriving.html#stand-alone-deriving)

This is actually the only way to derive an instance in Frege. The keyword is `derive`.

### [Relaxed rules for the instance head](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/type-class-extensions.html#flexible-instance-head)

Instance heads may use type synonyms. So the following is legal.

   type Point a = (a,a)
   instance C (Point a) where ...

In addition, concrete types may be given instead of type variables. For example:

    instance C (Maybe Int) where ...

However, for every class `C` and type constructor `T` there must be still at most one `C` instance for applications of `T`. For example, we may not subsequently define

    instance C (Maybe Double) where ... -- wrong because of C (Maybe Int) 

### [Type signatures in instance declarations](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/type-class-extensions.html#instance-sigs)

This is allowed in Frege, and the supplied signatures get checked for correctness. 

### [Explicit universal quantification](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/other-type-extensions.html#explicit-foralls) and [Arbitrary-rank polymorphism](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/other-type-extensions.html#universal-quantification)

Explicit `forall` types can occur on the right hand side of a type definition or in type signatures, that is, in the context of a `::`. The consequence is that the following is a syntax error:
    data T = T (forall x.x->x)   -- syntax error
but the equivalent in record notation is ok
    data F = F  {fun :: forall x.x->x} -- ok
as well as
    type I = forall x. x->x
    data T = T I

