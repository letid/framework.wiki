```php
<?php
namespace App;
class Application extends \Letid\Http\Request
{
    protected $page = array(
        'home'=>array(
            'Class'=>'home',
            'Method'=>'home',
            'Menu'=>'Home'
        ),
        'about-us'=>array(
        	'Method'=>'aboutUs',
        	'Menu'=>'About us'
        ),
        'terms'=>array(
        	'Method'=>'terms',
        	'Menu'=>'Terms'
        ),
        'privacy'=>array(
        	'Method'=>'privacy',
        	'Menu'=>'Privacy'
        ),
        'signin'=>array(
            'Class'=>'sign',
            'Method'=>'signin',
            'Menu'=>'Signin',
            'Type'=>'user'
        ),
        'signup'=>array(
            'Class'=>'sign',
            'Method'=>'signup',
            'Menu'=>'Signup',
            'Type'=>'user'
        ),
        'user'=>array(
            'Class'=>'sign',
            'Method'=>'user',
            'Menu'=>'User',
            'Type'=>'user'
        ),
        'signout'=>array(
            'Menu'=>'Signout',
            'Type'=>'user'
        ),
        'forgot-password'=>array(
            'Class'=>'sign',
            'Method'=>'forgotPassword',
            'Menu'=>'Forgot password',
            'Type'=>'user'
        )
    );
    protected $config = array(
        'version'=>'1.0.9.4'
    );
}
```