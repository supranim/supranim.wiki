Registering your application routes is simple. Supranim uses a declarative syntax to define routes within your application. You can define routes in the `routes.nim` file located in the root `src` directory of your project.

> [!NOTE]  
> The `routes.nim` file is automatically imported into your application during initialization. There is no need to manually import it. Also, there is no need to import controller modules; Supranim handles this for you.

### Registering Routes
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
...