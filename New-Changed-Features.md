# New or Changed Features

This page provides a quick overview of added or changed features and when they have been introduced.

### October 11, 2012: Single `.` can act as function composition operator

To further enhance Haskell compatibility, the token `.` will be regarded as if it was `•` if (at least) one of the following conditions holds:

1. The token preceeding `.` is `(`
2. The token following `.` is `)`
3. The tokens on both side of `.` are separated by whitespace.

Note that we speak here about the token `.` **not** about the character.
Hence, the dots in qualified names and multi-character operators like `..` are not affected.

Here is an example:

    x = (.) f g    -- by rules 1 and 2 same as (•) f g
    x = (f.) g     -- by rule 2        same as (f•) g
    x = (.g) f     -- by rule 1        same as (•g) f
    x = f . g      -- by rule 3        same as f • g

Note that it is not possible to mention a single `.` in an infix declaration.
This would be like saying: *We have 3 planets between sun and earth: merkur, the morning star and the evening star.*

It is possible that this change breaks existing code. Yet, in the some 30.000 lines of the frege system there was only 1 instance where this happened. 
Hence, it looks like the benefits outweigh the possible harm. 

### May 2012: Instances for function types fully supported

There are no restrictions anymore regarding function instances. All of the following can be used now:

    instance C1 (->)
    instance C2 (->) a   -- sorry, not (a ->)
    instance C3 (a -> b) -- or, likewise (->) a b

### May 2012: Polymorphic record fields

The type of any record field can now be polymorphic, i.e. it may introduce type variables that are not parameters of the data type the constructor that contains the record field belongs to. Here is a simple example:

    data F b = F { fun :: forall a. b a -> b a }

    foo :: F []
    foo = F reverse

    bar :: F m -> m a -> m b -> (m a, m b)
    bar F{fun} as bs = (fun as, fun bs)

    baz = bar foo [0,1] [true,false]          -- ([1,0], [false, true])
    drp = bar (F (drop 1)) [0,1] [true,false] -- ([1], [false])

The example is a bit contrived insofar as `bar` could be made simpler by just taking a rank 2 function instead of a record that holds a rank 2 function.