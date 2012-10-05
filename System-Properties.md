The following properties that affect Frege can be passed to the java command with the `-D` flag:

<table>
  <thead>
    <tr>
      <td>Property</td>
      <td>Type</td>
      <td>Default</td>
      <td>Purpose</td>
      <td>Affected</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>frege.javac</td>
      <td>String</td>
      <td>javac</td>
      <td>specify path and options of the program that is called by the Frege compiler to compile Java source code.</td>
      <td>Compiler</td>
    </tr>    
    <tr>
      <td></td>
      <td></td>
      <td></td>
      <td></td>
      <td>Affected </td>
    </tr>   
    <tr>
      <td>frege.prelude</td>
      <td>String</td>
      <td>frege.Prelude</td>
      <td>name of module that is imported automatically in non-prelude packages</td>
      <td>Compiler</td>
    </tr>    
    <tr>
      <td>frege.parallel</td>
      <td>Bool</td>
      <td>true</td>
      <td>run Frege programs in a fork/join task</td>
      <td>All programs</td>
    </tr>
  </tbody>
</table>
