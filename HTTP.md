## Routing
Go-Web encapsulate `Gorilla Mux <https://github.com/gorilla/mux>`_ to handles every HTTP requests. A `routing.yml` contains
the definitions of every route. Updating routes is simple and requires little changes to routing.yml file, which is located in the root folder of the project. The definition of a route is, in fact, straightforward and routes can be organized in groups.

A route is defined by:

* **routes**
    * contains a list of single routes
* **group**
    * contains a list of single routes
    * must have the _prefix_ field.
* **path**
    * describes the URI of the route
    * a path is expressed as a string which could define parameters and supports regular expressions as gorilla/mux does
    * requests targeting undefined routes will cause a “client error” response with HTTP status 404 (not found)
    * example: *‘‘/hello-world’’*
* **action**
    * describes the destination of a route as a combination of a controller and one of its functions
    * an action is expressed as the string <controller name>@<function name>
    * if the action cannot be resolved (undefined controller or action), Go-Web will produce an error
    * example: **SampleController@Main**
* **method**
    * describes the HTTP verb supported by the route
    * a method must be one of the verbs supported by HTTP, i.e.:
        * GET
        * HEAD
        * POST
        * PUT
        * DELETE
        * CONNECT
        * OPTIONS
        * TRACE
        * PATCH
    * requests targeting an existing route with a wrong method (i.e. one that is not supported by the route) will cause a “client error” response with HTTP status 405 (method not allowed)
* **middleware** (optionals)
    * represents the ordered list of middlewares that will process the request received by the route before performing the route’s action
    * the value of this property is a yml list of strings which must identify existing middlewares
    * example: Logging
* **descriptions** (optionals)
    * a string describing the purpose of the route
    * example: Returns JSON {‘‘message’’: ‘‘Hello World’’}
* **prefix**: (only in groups)
    * describes prefix URL that will be added to every child route

```
# Example of routing.yml

# Define single routes
routes:
  home:
    path: "/"
    action: "HomeController@Main"
    method: "GET"
    description: "Main access to Go-Web application"
    middleware:
      - RateLimiter
      - Logging
  user:
    path: "/user"
    action: "UserController@Info"
    method: "GET"
    description: "Retrieve user data"
    middleware:
      - RateLimiter
      - Logging
      - Auth
#Define groups of routes
groups:
  admin:
    prefix: "/admin"
    routes:
      test:
        path: "/test"
        action: "UserController@Profile"
        method: "GET"
        description: "Test user authentication"
        middleware:
          - Logging
          - RateLimiter
          - RefreshToken
    middleware:
      - RefreshToken
      - Auth
```

## Controllers
Being a MVC framework, Go-Web encourages the use of controllers, i.e. containers of the business logic of the application.
For instance, the controller named “SampleController” can be created by running command:

```
./alfred controller:create sample
```

Go-Web will create the the .go file containing controller named “SampleController” in folder:
_<go-web>/app/http/controller_

The content of the newly created file will be:

```
    package controller

    import "github.com/RobyFerro/go-web-framework"

    type SampleController struct{
        gwf.BaseController
    }

    // Main controller method
    func (c *SampleController) Main(){
        // Insert your custom logic
    }
```

When creating a controller, Go-Web will add to it the function Main, which could be expanded with some logic,
as shown in following code; controllers can be extended by adding new public functions.

```
    // Sample controller
    package controller

    import (
        "github.com/RobyFerro/go-web-framework"
        "github.com/RobyFerro/go-web/exception"
    )

    type SampleController struct{
        gwf.BaseController
    }

    // Main controller method
    func (c *SampleController) Main() {
        _, err := c.Response.Write([]byte("Hello world")) if err != nil {
            exception.ProcessError(err)
        }
    }
```

To gain access to everything underlying a Go-Web controller, including HTTP request and response, a controller needs to extend gwf.BaseController.
Because the service container is used to “resolve” all controllers in Go-Web, developers can type- hint any of their dependency because they will be injected into the controller instance, as represented by the following code:

```
    // Dependency injection in controller
    package controller

    import (
        "github.com/RobyFerro/go-web-framework" 
        "github.com/RobyFerro/go-web/database/model" 
        "github.com/jinzhu/gorm"
    )

    type SampleController struct{
        gwf.BaseController
    }

    // Main controller method
    func (c *SampleController) Main(db *gorm.DB) {
        var user model.User
        if err := db.Find(&user).Error;err != nil {
            gwf.ProcessError(err)
        }
    }
```

## Middleware
Middleware provide a convenient mechanism for inspecting and filtering HTTP requests entering your application.
Like controllers, a middleware can be created with command:

.. highlights:: ./alfred middleware:create <middleware name>

For instance, middleware named “batman” can be created by running command:

.. highlights:: ./alfred middleware:create batman

After executing the command, the newly created middleware will be available in folder:

.. highlights:: <go-web>/app/http/middleware

```
package middleware

import (
	"net/http"
)

type BatmanMiddleware struct {
    Name        string
    Description string
}

// Handle description
func (BatmanMiddleware) Handle(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Do stuff here
	})
}
```

To enable our new middleware we need to register it in the Go-Web register (register/register.go).
```
Middleware = register.MiddlewareRegister{
	List: []interface{}{
		// ... Other middlewares
		&middleware.BatmanMiddleware{
			Name:        "Batman",
			Description: "Protect Gotam City",
		},
	},
}
```
As described previously, middlewares can be used for pre/post processing requests. You can enable specific middleware over routes by adding it's name in middleware field located in the routing.yml file.
```
login:
    path: "/login"
    action: "AuthController@JWTAuthentication"
    method: "POST"
    description: "Perform login"
    middleware:
      - Logging
      - Batman
```

.. note::
    Check `Gorilla Mux Middleware <https://github.com/gorilla/mux#middleware>`_ definition to more info about middlewares.



