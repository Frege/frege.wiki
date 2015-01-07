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
unless there is no corresponding source file, in order to find even more dependencies transitivly.

The handling of modules required to get build on the command line and dependend modules differs insofar, as for the latter it is ok when only a class file is present somewhere on the class path. In this case, it is assumed that it is a library module which is up to date and does not need a rebuild.

A module will be recompiled in the following cases:

* There does not exist a corresponding class file in the target path, or the source file is newer than the class file.
* Any of the dependencies of a module needs to get recompiled.

Recompilation of a module takes place only after all dependencies have been checked and their recompilations, if any, were successful. The order of the _ITEMs_ on the command line is thus irrelevant, they are processed in dependency order.

Make mode employs concurrency whenever possible. Parsing of source files can be done concurrently with any other activity. Modules that do not depend on each other can be compiled in parallel. If some module needs to get compiled, all modules that depend on it can be compiled as soon as the code generation finishes successfully, and the java compilation phase runs concurrently.

# FLAGS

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