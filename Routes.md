Registering your application routes is simple. Supranim uses a declarative syntax to define routes within your application. You can define routes in the `routes.nim` file located in the root `src` directory of your project.

> [!NOTE]  
> The `routes.nim` file is automatically imported into your application during initialization. There is no need to manually import it. Also, there is no need to import controller modules; Supranim handles this for you.

## Registering Routes
```nim
routes:
  get "/":
    # GET route links to a `getHomepage` controller handler

  get "/contact":
    # GET route links to `getContactPage`
  
  post "/contact":
    # POST route links to `postContactForm`

  get "/posts/{url:slug}:
    # GET route links to `getPostsUrl`

```

Supranim automatically links each route to a corresponding controller based on the route path and HTTP method. For example, a `get "/"` links to the `getHomepage` handler (where the verb is prefixed to the route path).


## Protected Routes

### Middleware
Protect your routes by applying middleware using pragmas. For example, to protect a dashboard route with authentication middleware, you can do the following:

```nim
routes:
  get "/dashboard" {.middleware: [authenticate].}
    # GET route links to `getDashboard` with authentication middleware
```

### Afterware
You can also apply afterware to routes using pragmas. Afterware runs after the main controller handler has executed. For example, to log access to a route, you can do the following:
_TODO_

> [!NOTE]
> Supranim can automatically apply middleware to routes using pragmas. In the example above, the `authenticate` middleware is located in the `src/middleware/` directory of your project. For more details on middleware, see the [Middleware Documentation](https://github.com/supranim/supranim/wiki/Middlewares).