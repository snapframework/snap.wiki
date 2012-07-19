Snaplets are an abstraction for building web apps with composable parts.

# Using Snaplets

# Writing Snaplets

## Calling snaplets from other snaplets

Let's say we have an application with the following top-level state type that uses two snaplets as follows:

    data App = App
        { _logger :: Snaplet Logger
        , _wiki   :: Snaplet Wiki
        }

You're writing the wiki snaplet and you want to make it call the logger snaplet.  How do you go about doing this?  There are several possible approaches:

### Specialize to App

    Handler App v a

Perhaps the simplest way of allowing your snaplet to use other snaplets is to use App for the base state of your snaplet's handlers.  This makes it easy to call the logger snaplet using the withTop function.  The problem with this is that your wiki snaplet cannot be reused because it depends on the App data type which is specific to your application.  If you are not reusing the snaplet, you might as well just build it into your application directly and skip the extra snaplet infrastructure, so this approach should never be used.

### Pass a lens to handlers

    Lens b (Snaplet Logger) -> Handler b v a

Since a lens is a pointer to a snaplet, you could just pass the logger lens as a parameter to any wiki handler function that needs to call the logger snaplet.  Then the handler function can just call the logger function it needs using withTop and the lens that was passed in.  The downside to this approach is every time a wiki handler function is called that needs the logger, the user will have to pass in the lens.  This could get annoying very quickly.

### Pass a lens to the initializer

    Handler b (Wiki b) a

The logical way to fix the problem with the last approach is to pass the logger lens to the wiki snaplet once so that all the wiki handlers can use it.  The way to do this is to pass the lens to the wiki initializer and store the lens in the wiki's state type.  It would look something like this:

    data Wiki b = Wiki
        { loggerLens :: Lens b (Snaplet Logger)
        , ... -- the rest of the wiki state
        }
    initWiki lens = makeSnaplet ... $ do
        ...
        return $ Wiki lens ...

The initializer stores the lens in the wiki state data structure and the handlers use it to call the logger handlers.

### Pass a Handler to the Initializer

It may be the case that the wiki snaplet only needs one or two functions provided by the logger snaplet.  If that is the case, then instead of passing the logger lens into the wiki initializer, you could pass the actual handlers into the wiki initializer.  It might look something like this:

    data Wiki b = Wiki
        { writeLogHandler :: Handler b b ()
        , clearLogHandler :: Handler b b ()
        , ...
        }

    initWiki writeHandler clearHandler = makeSnaplet ... $ do
        ...
        return $ Wiki writeHandler clearHandler ...

This approach has some desireable properties.  First, it's completely independent of your choice of logger snaplet.  In the previous approach the wiki snaplet would have the logger package as a dependency.  This forces the user to use the logger you chose.  They wouldn't necessarily have to use it for all their other logging needs, but they'd have to include in their application to pass to the wiki snaplet.  This approach can work with any logger.  In that sense, it is very flexible and future-proof.

The problem with this approach is that it won't be appropriate for all situations.  What if the wiki snaplet needed to use 20 different functions exported by the logger snaplet?  In that case you'd have to pass all of them to the wiki initializer, which would be painful.  This is where the previous approach of passing in a lens becomes very convenient.  The lens gives you access to every logger function.  So in that sense, the lens approach is more flexible and future-proof.

### Use a HasLogger type class

#### Lens approach

    loggerLens :: Lens (Snaplet b) (Snaplet (Logger b))

#### Monad approach

    getLogger :: m Logger

### Change the structure and have the wiki snaplet include the logger as a subsnaplet

