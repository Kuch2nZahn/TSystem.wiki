# Call a method from another module
The following example shows how to call a method of another module. Here, in Module A, we have a class called "TestClass" with a method "foo()" that just prints a string to the console:

```java
public class TestClass{
    public void foo(){
        System.out.println("Hello World!");
    }
}
```

Now, in order for this method to be called from another module, it needs to be assigned a service ID using the @ServiceMethod annotation. It is important that the ServiceID only occurs once in the module and not in any other module, otherwise errors can occur. It is recommended to use the module ID with a unique service ID. Our module is called A and the method prints a text, so we use the service ID "A-printText" here. However, the name of the ID can be chosen freely.

```java
public class TestClass{
    @ServiceMethod(serviceID = "A-printText")
    public void foo(){
        System.out.println("Hello World!");
    }
}
```

Now we have to register the method. For this it is important that the module can be reached via a local server. The local server is initialized in the module's onEnable() method:

```java
LocalServer localServer = new LocalServer(port);
localServer.start();
```

The port of the server can be found in the config.yml of the plugin. You can find out more [here](https://github.com/TheWebcode/TSystem/wiki/Filemanagement).

Now that we've started the server, we still need to register the method. We also do this in the onEnable method of our module. Depending on whether the method is dependent on an instance of an object, this object is transferred here at the same time. If no object is passed, a new one will be created automatically. It is important to note that not every class can be created automatically. In the case of classes with a special constructor, for example, it is necessary to pass an object. In the following example, no object is passed, so a new instance of the class is created when the method is to be invoked:

```java
BungeeFileManager bungeeFileManager = new BungeeFileManager(this);
int port = bungeeFileManager.getConfiguration().getInt("localserver.port");
LocalServer localServer = new LocalServer(port);        
localServer.start();
localServer.register("io.github.thewebcode.testbungeemodule.TestClass"); //Path to the Class
```  
```java
localServer.register("A-printText", instance);
```

If you do not want a new instance of the class to be created when the method is called, then the following line with the respective instance must be added:

```java
localServer.register("A-printText", instance);
```
The ID of the method and the instance of the class are passed here.

Now the method is called by another module. To do this, a new ServerRequest is first created. This is passed the service ID of the method so that the method can be identified. If necessary, an Object[] can also be passed in order to pass parameters to the method. The TAPI will then transfer the request and the port of the server to the other module: 

```java
ServerRequest request = new ServerRequest("A-printText");
TAPI.get().sendRequest(request, 2223);
```

The method is now executed.

# Get a return value

For the next example, the "foo()" method no longer outputs text, but returns a string. We modified the method as follows:

```java
public class TestClass{
    @ServiceMethod(serviceID = "A-getText")
    public void foo(){
        return "Hello from another Module!";
    }
}
```

Here, too, a service ID is assigned to the method. If you want to get a return, only the way you make the request changes. First of all, it is important to give the request the port of your own server, i.e. the server from which the request comes. This is done with the .setReturningPort() method:

```java
ServerRequest request = new ServerRequest("service-1234");
request.setReturningPort(2222);
TAPI.get().sendRequest(request, 2223);
```

The return is then automatically sent back to the server. This can then be received and retrieved from the local server. However, since it takes a little time for the return to be sent back from the other server, it is advisable to wait (at least) 1 second before asking for the return. For this we use a BukkitRunnable. The full return query then looks like this:

```java
new BukkitRunnable(){
    @Override
    public void run() {
        ServerResponse response = module.getLocalServer().getResponse();
        if(response != null){
            String text = (String) response.getObject(); //This is the Text we got
        }
    }
}.runTaskLater(this, 1);
```

In this way it is therefore possible to receive a return.

