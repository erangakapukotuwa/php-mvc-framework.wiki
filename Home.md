# PHP MVC Framework

This is a simple documentation about the framework. Keep tracking the special things in this documentation till I produce a better documentation.

### Conventions 

#### routes
A route is consist of three main components. ex: `controller-name/methode-name/parameters`.

 01. Controller Name - This section is the controller. Every letter of the controller name should be in lowercase. Use a dash to separate words. The string `Controller` not a part of the rout. Let assume that your controller name is `BlogHolderController`. In that way the rout shoud be `blog-holder`.

 02. Method Name - This section names the method. We need to use same rules as controller name here also.
 ex: Let assume your method name is `listBlogPosts`, in that way the route is `list-blog-posts`.

 03. Parameters - For now we can pass a value to the method as the last components of the route.
 ex: `blog-holder/list-blog-post/year-2015`

### Controllers
Controller class name should be written in camel-case, first letter with Capital. The string `Controller` should be attached at the end of class name. The file name also has the same convention to save. 
 
  ex: The controller is `UserController` and the file name is `UserController.php`  

### Models 
Model class name should be written in camel-case, first letter with Capital. The string `Model` should be attached at the end of class name. The file name also has the same convention to save.
 
  ex: The controller is `UserModel` and the file name is `UserModel.php`   


 