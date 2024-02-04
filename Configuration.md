The config file is located at `config/sanctum-auth.php`
```php
<?php

use App\Models\User;
use Darkjinnee\SanctumAuth\Http\Requests\RegisterRequest;
use Darkjinnee\SanctumAuth\Http\Requests\TokenRequest;

return [

    /** Usernames developers */
    'developers' => ['test@gmail.com'],

    /** Default ability masks for access token */
    'masks' => ['api.auth.*'],

    /** Client verification mode from 0 to 3 */
    'verify' => [
        'enable' => true,
        'mode' => 0,
    ],

    /** Refresh token */
    'refresh_token' => [
        'enable' => true,
        'expiration' => null,
        'masks' => ['api.auth.refresh'],
    ],

    /** Auth fields for check */
    'fields' => [
        'username' => 'email',
        'password' => 'password',
    ],

    /** Classes */
    'classes' => [
        'register' => RegisterRequest::class,
        'token' => TokenRequest::class,
        'user' => User::class,
    ],
];

```
- `developers` - *Array of usernames developers*
- `masks` - *Default ability masks for access token*
- `verify` - *Client verification*
- `refresh_token` - *Refresh token*
- `fields` - *Auth fields for check*
- `classes` - *Classes*
