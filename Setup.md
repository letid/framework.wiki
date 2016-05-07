Once we done [initiating](Getting-started) our composer package, we need to [setup](Setup) and [configurate](Configuration) our application. In this *setup* we will learn *Letid* folders and file(Namespace) structure.
Before we begin, we need 3 folders under our working directory..

1. Public (web directories/public)
2. Applications (entire app/<appName>)
3. Configuration (config/Route)

# Public
Public directory contain our default PHP index file and other public accessible files such as favicon, robots, .htaccess. As it's received every HTTP requests, we will use PHP index file to connect our Applications Configuration. If we prefer other name than *public* there is not restriction for naming this folder.

*Preferable*: `public, www, root, html` etc...  
*default*: `public`

# Applications
The *Applications* folder will holds all of our applications in this package.

*Preferable*: `app, pro, root` etc...  
*default*: `app`

In order to change from the default *app*, we just need to add the following line in `config/Route.php` and replace $ADA value with desire name.

    protected $ADA = '../app/';

# Configuration
The *Configuration* folder has one file `Route.php` that hold the Core configuration for `$host, $dir, $config, ANS, ADR`

If we prefer other name than *config* there is not restriction for naming this folder. It's also possible that `Route.php` can be placed in our *Public* directory, however *Public* directory is not safe place for sensitive information.

*Preferable*: `config, host, common, shared, core` etc...  
*default*: `config`

Application (folder) => hostname (regex without slashs)

    protected $host = array(
        'localhost'=>"localhost",
        'example'=>array(
            "example.com",".example.com",".example."
        ),
        'storage-example'=>"storage.example"
    );

    protected $dir = array(
        'template'=>'template'
        'language'=>'language'
    );

    protected $config = array(
        'language_default'=>'en'
    );

the Application's Namespace.

    const ANS = __NAMESPACE__;

>:pushpin: this can not be modified!

the Application's Directory.

    const ADR = __DIR__;

>:pushpin: this can not be modified. Not in used (at the moment)!
