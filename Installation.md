Installation and integration instructions
* [Composer](#composer)
* [Publish](#publish)
* [Trait](#trait)

## Composer
To install the package, use the dependency manager by running the following command:
``` bash
$ composer require darkjinnee/sanctum-auth
```

## Publish
Publish configuration file `config/sanctum-auth.php` by running the following Artisan command.  
Configuration file will be placed in your application's config directory:
```bash
$ php artisan vendor:publish --provider="Darkjinnee\SanctumAuth\SanctumAuthServiceProvider"
```

## Trait
Before you start filtering, your user model must use `Darkjinnee\SanctumAuth\Traits\HasSanctumAuth` trait:
```php
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Darkjinnee\SanctumAuth\Traits\HasSanctumAuth;
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasSanctumAuth, HasApiTokens, HasFactory, Notifiable;
}
```
