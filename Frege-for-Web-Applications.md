There are multiple ways to create web applications with Frege.
* bare-bones Java Servlet support
* creating REST services with sparkjava plus DB access and view technology options
* full-stack webapps through Grails integration

Servlet Support
---------------
[Fregelet](https://github.com/mmhelloworld/fregelet) makes the Servlet API accessible from Frege.

Marimuthu has written a [blog post](http://mmhelloworld.blogspot.ch/2012/07/frege-servlet.html) on how to do this.

This approach is also used in the [online repl](http://try.frege-lang.org) and the respective code
can be found [here](https://github.com/Frege/try-frege/tree/master/try-frege-web/src/main).


REST APIs with Spark, DB, templating, and Angular
--------------------
The Frege-Spark integration is available [here](https://github.com/fregelab/chinook) consisting of [chinook](https://github.com/fregelab/chinook) for the REST access, [sirocco](https://github.com/fregelab/sirocco) for database access, and [diablo](https://github.com/fregelab/diablo) for html templating.

A full stack approach with views in Angular is provided by [rayokota](https://github.com/rayokota/generator-angular-chinook).

Grails integration
------------------
The [Grails plugin](https://github.com/Dierk/FregeGrailsPlugin) is used [here](https://github.com/Dierk/fregePluginApp/blob/game_only/grails-app/controllers/fregepluginapp/FooController.groovy) in order to implement a [Frege tic-tac-toe game](https://klondike.canoo.com/tictactoe/game).