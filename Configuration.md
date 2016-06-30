App/Route -> Http/Request
App/Application -> Http/Initiate
App/Authorization -> Http/Terminal
App/Page -> Http/Response
It's time to work with our Application. According to our [Getting started](Getting-started) and [Setup](Setup), we now having

    composer.json
    composer.lock
    vendor
    public
    config
    app

in our working directory. Let's assume that we have a domain call *www.example.com* for live and we will be coding/deploying in *localhost*. It's also the time to decide what's the namespace we would like to use in our project, but for this configuration we will use `App` for our namespace.

# Create a new PHP file `config\Route.php` and add the following code.
```php
<?php
namespace App;
class Route extends \Letid\Http\Request
{
    /*
        $host: Application (folder) => hostname (regex without slashs)
    */
    protected $host = array(
        'example'=>array(
            'example.com','.example.com','.example.', 'localhost'
        )
    );
    protected $dir = array(
		'template'=>'template',
		'language'=>'language'
	);
    protected $config = array(
        'language_default'=>'en'
    );
    /*
        ANS: the Application's Namespace!
    */
    const ANS = __NAMESPACE__;
    /*
        ADR: the Application's Directory!
    */
    const ADR = __DIR__;
}
```

# Create a new PHP file `public\index.php` and add the following code.
```php
<?php
/*
Default document
*/
require __DIR__.'/..'.$_SERVER['PHP_SELF'];
/*
    Initiate HTTP_HOST, REQUEST_URI according to the Application's Routine!
*/
$Application = new App\Route;
/*
    Request: Http
*/
$Application->Request();
/*
    Initiate: Configuration
*/
$Application->Initiate();
/*
    Response: Http
*/
$Application->Response();
```
>:pushpin: Most apache/nginx or other server that served PHP will use index.php for default document by default. If the server you are working with has different configuration, you have to follow it.

# Now, we need to tell *Composer* to autoload our configuration directory `config` by adding the following code to *composer.json*

    ...
    "autoload": {
        "psr-0": {
            "App": "config/"
        }
    }
    ...

That's it for the basic and primary configuration. We now have to give a command in terminal/command prompt to generate our configuration

    composer dump-autoload -o

Finally browse your application `http://localhost/`, if you see an error page that saying **Invalid configuration** you are on the right path of creating your application with *Letid*. *Invalid configuration* dedicate that there is no application exists in `app` directory!
>:pushpin: We assume that you have installed Composer and the server pointed to public directory that we've just created.
