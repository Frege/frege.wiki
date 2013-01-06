# Mapping of Frege Items

## Packages/Modules

A Frege module is compiled to a Java class that acts as namespace for the items defined in the module.

    module tutorial.Example where
    import frege.prelude.Floating
    
    quadrt :: Double -> Double
    quadrt = sqrt . sqrt

Here is an outline of the corresponding Java code (comments introduced manually):

    package tutorial;    // missing if Frege module name is a simple one

    import frege.prelude.PreludeList;  // Import of Frege modules
    import frege.prelude.Arrays;       // you didn't know they existed ...
    import frege.Prelude;
    import frege.prelude.Floating;     // ... and also explicitly imported ones.
    import frege.prelude.Maybe;
    import frege.prelude.PreludeBase;
    import frege.prelude.PreludeNative;
    import frege.prelude.PreludeMonad;
    import frege.prelude.PreludeText;

    @SuppressWarnings("unused")    // We'll have lots of unused local vars. Sorry.
    @frege.runtime.Meta.FregePackage(       // Meta information used when this
                                            // package is ever imported.
       source="/home/.../Example.fr", time=1357511227564L,
       ops={
            @frege.runtime.Meta.Operator(name="<$>", kind=0, prec=13),
       // ... and so on and on ....
    )
    final public class Example {            // the module namespace
        final public static Ĳ ĳ = new Ĳ();  // see explanation below
        final public static double quadrt(final double arg$1) {
            return java.lang.Math.sqrt(java.lang.Math.sqrt(arg$1));
        }
        public static class Ĳ  {
            public Ĳ() {}
        }
    }

