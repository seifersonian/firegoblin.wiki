# Front Controller Implementation

### Servlets
An important topic speaking of java MVC framework implementations is how to handle your servlets, because of they are the first layer of interaction you can control in your application.

In the stone age there was a common way to control access to different areas in your application: creating a servlet for every action you perform, but that was not a very good idea for many reasons. Starting with the problem that you have to repeat the code for handling the servlet call. Most of the time for example you don't care about if you want to use doPost or doGet method, you commonly send both to a single method.

Another con was that big applications imply a lot of actions, that means a lot of servlets, so __A LOT OF paths!!!!!!__. And it's obviously important to have short and self-explanatory names on our application urls, so multiple servlets make difficult to group and maintain the actions by url like _"/actiongroup/action"_.

Then someone come up with the idea that you can handle different requests using the same servlet ( I actually took the idea from _Struts_ ). But imagine using the same idea of controller code being implemented in the servlet class, makes a con on this unique servlet because of a lot of code written in the same class is difficult to maintain, but don't worry Front Controller design pattern to the rescue!!!.

###Front Controller
Now we know that using a single servlet is a good idea we must solve the next problem, and since this is a common problem in every web java system we will take advantage of a common solution: the front controller pattern. I will not explain the pattern ( but I can give you some interesting references at the end ) but  the main idea is to take all the requests using a simple controller, send them to a dispatcher which can classify the request and tell the correct helper to solve this request.

First thing we need is this simple controller, in this case we will use the servlet as our controller.
When someone makes a request, the servlet will redirect both doGet and doPost methods to a method called __listen__ which only task is to obtain the last part of URL and send it to the __dispatcher__, the dispatcher must identify if there's a helper that can solve that request and will delegate the task or if that request name is unknown then an exception or error is raised.

My idea of how to implement all of this is on the classes __com.seifernet.firegoblin.servlet.DispatcherServlet__, __com.seifernet.firegoblin.servlet.ContextServlet__ and __com.seifernet.firegoblin.dispatcher.ContextDispatcher__.

__The wiki page and the code in general is open to comments an recommendations, you can change the information, make orthographic or syntax corrections, or fork the repo and make pull requests.__ 

References:

[http://www.oracle.com/technetwork/java/frontcontroller-135648.html](http://www.oracle.com/technetwork/java/frontcontroller-135648.html)

[https://en.wikipedia.org/wiki/Front_Controller_pattern](https://en.wikipedia.org/wiki/Front_Controller_pattern)

Contact:
seifer.ch@gmail.com