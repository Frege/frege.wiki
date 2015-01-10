# NAME

fregec - command line compiler for the Frege language

# SYNOPSIS

    java -Xss2m fregec.jar [ FLAGS ] ITEM ...

# DESCRIPTION

The compiler operates either in normal mode or in make mode. Make mode can be selected with the `-make` option.

## Normal Mode

The given _ITEMs_ are processed in the order given in the following way:

1. if it is a frege source file, then this file gets compiled. 
2. if it is a directory, all frege source files found below it are compiled. The order of processing of individual files is undefined.
3. if it is a module name, the corresponding source file is looked up in the source path and gets compiled.

## Make Mode

In make mode, all source files given on the command line or found in directories given on the command line are first parsed to find out the module name and the dependencies. Likewise, if a module name is given, its corresponding source file is looked up in the source path and gets parsed. The result is an initial set of modules that will get (re)compiled unless they are up to date. This set gets subsequently
extended by the modules that are found as dependencies during parsing. The dependencies are also parsed
if there is a corresponding source file in order to find even more dependencies transitivly.

The handling of modules required to get build on the command line and dependend modules differs insofar, as for the latter it is ok when there is no source file present in the sourcepath. If a class file can be loaded, it is assumed that it is a library module which is up to date and does not need a rebuild.

A module will be recompiled in the following cases:

* There does not exist a corresponding class file in the target path, or the source file is newer than the class file.
* Any of the dependencies of a module needs to get recompiled.

Recompilation of a module takes place only after all dependencies have been checked and their recompilations, if any, were successful. The order of the _ITEMs_ on the command line is thus irrelevant, they are processed in dependency order.

Make mode employs concurrency whenever possible. Parsing of source files can be done concurrently with any other activity. Modules that do not depend on each other can be compiled in parallel. If some module needs to get compiled, all modules that depend on it can be compiled as soon as the code generation finishes successfully, and the java compilation phase runs concurrently.

# FLAGS

## Directories and Paths

  - `-d` *directory*

  Specifies target directory for \*.java and \*.class files. The directory is also added to the class path. It must exist prior invocation of the compiler. Defaults to the current directory `.`

  - `-fp` *path*

  Specifies additional directories, ZIP files or JAR files to add to the class path. The names are to be separated by the path separator of the platform (i.e. `:` for Unix, `;` for Windows). Class files of imported modules are searched in that path. The current class path of the running JVM plus the target directory are always on the class path.

  - `-sp` *sourcepath*

  Specifies one or more directories where frege source files can be found. Default is the current directory. When the compiler searches for a source file for some module `x.y.Z` it looks for `x/y/Z.fr` below each directory in the source path, in the order given.

  The source path is also handed down to the Java compiler. 

## Modes of operation

  - `-inline` optimize code by inlining inline-able functions
  - `-O`  optimize generated code even more. Implies `-inline`
  - `-make` operate in make mode
  - `-j` don't compile generated java files
   
## Diagnostics

  - `-comments` Generate commented Java code. This makes code generation substantially slower, but can be useful at times.

  - `-hints` Print more detailed error and more warning messages.

  - `-nowarn` Not recommended. Suppress warnings like those about incomplete pattern matches.

  - `-v` be chatty and emit more or less useless statistical information.

  - `-explain` i[-j] 

  Print some debugging otuput from type checker regarding line(s) *i* (to *j* ). May help to  understand otherwise inexplicable type errors better.

## Presentation of types

These options determine how types are presented in compiler diagnostic messages, but also in tools that use the compiler code like IDE and documentation tool. Two choices are to be made: should the compiler use unicode or ASCII symbols? And, from which alphabet to draw characters to construct type variable names?

  - `-ascii`  use ASCII symbols for `forall`, `->`, `=>` and `::`
  - `-symbols` use `∀`, `→`, `⇒` and `∷` instead. This is the default.
  - `-latin` construct variable names from the latin alphabet
  - `-greek` construct variable names from the greek alphabet. This is the default.
  - `-fraktur` construct variable names from fraktur letters

Here is the type of `return` with `-ascii -latin` and `-symbols -fraktur` for contrast:

    return :: Monad m => a -> m a
    return ∷ Monad 𝖒 ⇒ 𝖆 → 𝖒 𝖆

## Other

  - `-enc` *charset*

  The character set of frege source files. When not specified, `UTF-8` is assumed. The value `DEFAULT` selects the default charset of the running JVM.

  Note that intermediate Java source files will always be in UTF-8.

  - `-prefix` *name*

  Prefix for package names. Used in compiler development to avoid interference between running and compiled classes.

copied from frege.compiler.Main:
<pre><code>
    "       -d directory    target directory for *.java and *.class files",
    "       -fp classpath   where to find imported frege packages",
    "       -enc charset    charset for source code files, standard is UTF-8",
    "       -enc DEFAULT    platform default charset for source code files",
    "       -nocp           exclude java classpath from -fp",
    "       -hints          print more detailed error messages and warnings",
    "       -inline         inline functions where possible",
    "       -comments       generate commented code",
    "       -strict         enable strict(er) semantics (eperimental)",
    "       -explain i[-j]  print some debugging output from type checker",
    "                       regarding line(s) i (to j). May help to understand",
    "                       inexplicable type errors better.",
    "       -nowarn         don't print warnings (not recommended)",
    "       -v              verbose mode on",
    "       -make           build outdated or missing imports",
    "       -sp srcpath     look for source files in srcpath, default is .",
    "       -j              do not run the java compiler",
    "       -prefix stage   prefix for package names, used in compiler development",
    "       -xN             debugging output from pass N, where N elem [1..9]",
    "       -xt             debugging output from type checker",
    "       -xo             debugging output from optimizer",
    "       -xs             debugging output from strictness analysis",
    "       -xg             debugging output from code generation",
    "       -xr i[-j]       confine tracing to range of line numbers or just a line",
    "                       multiple ranges can be specified",
</code></pre>