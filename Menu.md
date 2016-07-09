`$this->menu();`
```php
<?php
namespace app\map;
class home extends app\mapController
{
    public function __construct()
    {
        /*
        constructor
        */
    }
    public function home()
    {
        $this->menu();
    }
}
```
## Option
    $this->menu(
        array(
            'varName'=>'menu_',
            'menu'=>'ol',
            'menuClass'=>'menu',
            'list'=>'li',
            'suffixChild'=>'Child',
            'activeClass'=>'active',
            'hasChild'=>'hasChild',
            'type'=>'page'
        )
    );

## Template
```html
<header>
    <div>{menu_page}</div>
    <div>{menu_user}</div>
</header>
```
## Print
```html
<header>
    <div>
        <ol class="menu page">
            <li class="home active"><a href="/home">Home</a></li>
            <li class="music hasChild"><a href="/music">Music</a>
                <ol class="menu">
                    <li class="album"><a href="/music/album">Album</a></li>
                    <li class="artist"><a href="/music/artist">Artist</a></li>
                </ol>
            </li>
        </ol>
    </div>
    <div>
        <ol class="menu user">
            <li class="login"><a href="/login">Login</a></li>
            <li class="forgot-password"><a href="/forgot-password">Forgot password</a></li>
            <li class="register"><a href="/register">Register</a></li>
        </ol>
    </div>
</header>
```
## Page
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
        'music'=>array(
            'Class'=>'music',
            'album'=>array(
                'Method'=>'album'
            ),
            'artist'=>array(
                'Method'=>'artist'
            )
        ),
        'redirect'=>array(
            'Menu'=>'Redirect',
            'Link'=>'http://www.google.com',
            'Type'=>false
        ),
        'login'=>array(
            'Class'=>'user',
            'Method'=>'login',
            'Menu'=>'Login',
            'Type'=>'user'
        ),
        'forgot-password'=>array(
            'Class'=>'user',
            'Method'=>'forgotPassword',
            'Menu'=>'Forgot password',
            'Type'=>'user'
        ),
        'register'=>array(
            'Class'=>'user',
            'Method'=>'register',
            'Menu'=>'Register',
            'Type'=>'user'
        )
    );
}
```