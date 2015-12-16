Using firegoblin via maven on web applications is easy, it requires just a few configuration tasks,
first of all we need a JEE project that uses maven

First step consist in adding the dependency to the project's __pom.xml__
```
<dependencies>
	...

	<dependency>
		<groupId>com.seifernet</groupId>
		<artifactId>firegoblin</artifactId>
		<version>1.0.0</version>
	</dependency>

	...
</dependencies>
```
There's actually only one version of the project but in the future I recommend checking for the latest version available

Next step is to implement our dispatcher
```
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.seifernet.firegoblin.dispatcher.ContextDispatcher;
import com.seifernet.firegoblin.servlet.ContextServlet;

//Dispatcher must implement ContextDispatcher class
public class Dispatcher implements ContextDispatcher{
	
	//This attribute keeps the response type to use
	private int responseType;
	
	//Valid URL action definitions 
	private static final String INDEX_ACTION = "/index";
	private static final String ERROR_404_ACTION = "/error404";
	private static final String ERROR_500_ACTION = "/error500";
	
	//Constructor set by default to the most used 
	//response type, check available response types
	public Dispatcher(  ){
		responseType = ContextServlet.HTTP_RESPONSE;
	}
	
	//Dispatcher implementation
	@Override
	public String dispatchAction( HttpServletRequest request, HttpServletResponse response, String action ) {
		//This switch search over the valid URL definitions and
		//send the job to specialized helpers
		switch( action ){
			case INDEX_ACTION:
				//You should implement here the helper method to solve the index task
				break;
			case ERROR_500_ACTION:
				break;
			case ERROR_404_ACTION: default:
		}
		
		return "";
	}

	//This method is necessary on the framework, it cant return
	//a fixed value but I recommend using an attribute, valid response types are defined on
	//ContextServlet class
	@Override
	public int getResponseType() {
		return responseType;
	}

}
```