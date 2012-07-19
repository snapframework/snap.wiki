Snaplets are an abstraction for building web apps with composable parts.

# Using Snaplets

# Writing Snaplets

## Calling snaplets from other snaplets

Let's say we have an app with two snaplets, a logger and a wiki.  You're writing the wiki snaplet and you want to make it call the logger snaplet.  How do you go about doing this?  There are several possible approaches:

### Handler App v a

### Lens b (Snaplet Logger) -> Handler b v a

### Pass a lens to the Initializer

    Handler b (Wiki b) a

The initializer stores the lens in the wiki state data structure and the handlers use it to call the logger handlers.

### Pass a Handler to the Initializer

    Handler b (Wiki b) a

The initializer stoes handlers in the wiki state data structure and the handlers retrieve them and call them directly.

### Use a HasLogger type class

#### Lens approach

    loggerLens :: Lens (Snaplet b) (Snaplet (Logger b))

#### Monad approach

    getLogger :: m Logger

### Change the structure and have the wiki snaplet include the logger as a subsnaplet

