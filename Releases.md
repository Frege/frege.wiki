#summary Overview of releases of downloadable content.
#labels Phase-QA

<table>
  <thead>
    <tr>
      <td>Release Number</td>
      <td>Compatibility</td>
      <td>Short description</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>3.17.118</td>
      <td>binary</td>
      <td>get rid of JDK 6</td>
   </tr>
    <tr>
      <td>3.17.148</td>
      <td>source</td>
      <td>Issues #4 and #6</td>
   </tr>
    <tr>
      <td>3.17.152</td>
      <td>binary</td>
      <td>Support for fork/join aka `par`</td>
   </tr>
    <tr>
      <td>3.17.166</td>
      <td>lang</td>
      <td>switch to Haskell style comments, backwards incompatible</td>
   </tr>
    <tr>
      <td>3.17.175</td>
      <td>usability</td>
      <td>turn off irritating warning, fold/foldl/foldl' in Prelude</td>
   </tr>
    <tr>
      <td>3.17.178</td>
      <td>binary</td>
      <td>fixed issue 7 and issue 9</td>
   </tr>
    <tr>
      <td>3.17.202</td>
      <td>lang</td>
      <td>improved import</td>
   </tr>
    <tr>
      <td>3.17.232</td>
      <td>source all</td>
      <td>modularization of Prelude, Show is Haskell compatible</td>
   </tr>
    <tr>
      <td>3.18.0</td>
      <td>source all</td>
      <td>new code generation</td>
   </tr>
    <tr>
      <td>3.18.70</td>
      <td>binary</td>
      <td>fixed issue 19 and issue20</td>
   </tr>
    <tr>
      <td>3.18.110</td>
      <td>lang</td>
      <td>no more qualified operators</td>
   </tr>
    <tr>
      <td>3.18.120</td>
      <td>source all</td>
      <td>more persistent names for lambdas</td>
   </tr>
    <tr>
      <td colspan="3" align="center">1st fregIDE version</td>
   </tr>
    <tr>
      <td>3.19.9</td>
      <td>source all</td>
      <td>Data.List, Data.Maybe, Control.Monad</td>
   </tr>
    <tr>
      <td colspan="3" align="center">2nd fregIDE version with outline view</td>
    </tr>
    <tr>
      <td>3.19.112a</td>
      <td>source all</td>
      <td>compiler, language, library</td>
    </tr>
    <tr>
      <td colspan="3" align="center">3rd fregIDE version with mouse over</td>
   </tr>
  </tbody>
</table>

||*Release Number*||*Compatibility*||*Short description*||
--||3.17.118||binary||get rid of JDK 6||
--||3.17.148||source||Issues #4 and #6||
--||3.17.152||binary||Support for fork/join aka `par`||
-- ||3.17.166||lang||switch to Haskell style comments, backwards incompatible||
--||3.17.175||usability||turn off irritating warning, fold/foldl/foldl' in Prelude||
--||3.17.178||binary||fixed issue 7 and issue 9||
--||3.17.202||lang||improved import||
--||3.17.232||source all||modularization of Prelude, Show is Haskell compatible||
--||3.18.0||source all||new code generation||
-- ||3.18.70||binary||fixed issue 19 and issue20||
--||3.18.110||lang||no more qualified operators||
--||3.18.120||source all||more persistent names for lambdas||
|| || ||first fregIDE version||
--||3.19.9||source all||Data.List, Data.Maybe, Control.Monad||
|| || ||2nd fregIDE version with outline view||
--||3.19.112a||source all||compiler, language, library||
|| || ||3rd fregIDE version with mouse over||

##Compatibility

In the table above the level of backward compatibility relative to the previous release is given.

The levels are (in decreasing severity):

  * *lang* Language level changes may result in compiler errors on source code that compiled fine on the previous version. 
  * *source* Changes in libraries, all code that uses this library must be recompiled. *source all* means all source code must be recompiled due to changes in the base library or runtime system.
  * *binary* Changes are binary compatible and only add new functionality (such as a new library)
  * *usability* backward compatibility is not affected


If one ignores backward compatibility issues, running code compiled with previous versions may lead to crashes with ClassNotFound or MethodNotFound or other mysterious exceptions. In such cases, remove *all* Frege generated class files and re-compile your sources.