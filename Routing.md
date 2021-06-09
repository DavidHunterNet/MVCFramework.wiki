# Creating Routes

The information on this page assumes you have completed the getting started section.

## Route Syntax and Explanation

A route is basically a way of taking the current request and maping it to a controller method for further processing.

How you choose to do this is up to you. Either add them all in the same file (`init.php` or equivilant created previously), or put them in a separate file (e.g. `routes.php`) and `require_once` that file in above the router execution.

When creating a route, use the Router's `add()` method with the following syntax.

```php
$router->add( String $method, $hostname, String $path, array $callback );
```

The first parameter `String $method` is a string containing either `GET`, `POST`, etc.

Second parameter `$hostname` is either a string or an array containing the hostname(s)/domain(s) the request applies to.

Third `String $path` is a string containing the path (e.g. `/something` or `something` as the leading and trailing slashes are optional). For the initial front page, use a slash on its own or an empty string.

Lastly `array $callback` is an array containing the controller instance as the first element, and the method name as a string (e.g. `someMethod`) for the second element. Checks will be made to ensure it is a valid callback.

### Example Code

```php
$router->add( "GET", "www.domain.com", "/", array( $mainController, "frontPage" ) );
```

#### UPDATE

As of commit `3dcfcee76d2006b98640376c5b6b6c63c63e2ca0`, you can provide an array of Strings as the hostname whenever a route should apply to multiple hostnames/domains instead of providing a String for a single hostname. Both ways are accepted.

```php
$router->add( "GET", array( "domain.com", "www.domain.com" ), "/", array( $mainController, "frontPage" ) );
```

## Error Routes

`Currently only supports 404 Not Found errors!`

I've messed with the handling of not found pages before, they are really easy to implement, however this time I wanted to do better.

No longer do you have to stick to the one `not found` error screen for your project! If you have multiple sections, and brand them differently, then give them a matching `not found` error screen! (Or just use the one global not found screen, whatever).

Define an error route similarly to how you define a normal route, with a couple of slight differences.

```php
$router->addError( String $code, String $method, String $host, String $path, array $callback );
```

First Parameter is a String containing the code of the error. `notfound` is the only one currently supported, with more on the roadmap.

The other parameters are basically the same as a normal route, except for the `$path` parameter. This is actually a base path for where you want the error page applied.

For a blog section with a sample path of `/blog/post/hello-world`, just put `/blog` or `blog`. To apply globally, just use a forward slash on its own or an empty string.

### Example Code

```php
$router->addError( "notfound", "GET", "www.domain.com", "/", array( $mainController, "some_notfound_method" ) );
```

## Resolving Routes

In the getting started section, you saw the router's `execute()` method. This automatically resolves a route and then executes the logic defined in the controller.

What if you just need to get the Route? Enter the `resolve()` method.

I couldn't think of a use case for this when I created it, other than to assist the `execute()` method, and allow for potential future opportunities, so here it is.

```php
$router->resolve( String $method, String $host, String $path );
```

It takes the method, host, and path as strings for the route you wish to resolve. Resolving finds a route based on the parameters provided and returns its callback if found.

An attempt will be made to resolve to an error route automatically upon failure.

### Resolving Errors

This effectively does the same as resolving a normal route, but resolves it to the error route defined for the provided parameters without executing it.

```php
$router->resolveError( String $code, String $method, String $host, String $base_path );
```

The only supported code currently is `notfound` with more on the roadmap.

## Continue Reading

Learn how to make a controller to use with this route in the section on Controllers.