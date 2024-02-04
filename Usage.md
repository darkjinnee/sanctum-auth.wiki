Instructions for usage
* [Routes](#creating-filter)

## Routes
```php
use Darkjinnee\SanctumAuth\Http\Controllers\RefreshController;
use Darkjinnee\SanctumAuth\Http\Controllers\RegisterController;
use Darkjinnee\SanctumAuth\Http\Controllers\TokenController;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| API Routes
|--------------------------------------------------------------------------
|
| Here is where you can register API routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| is assigned the "api" middleware group. Enjoy building your API!
|
*/

Route::prefix('auth')
    ->name('auth.')
    ->group(function () {
        Route::put('/refresh', RefreshController::class)
            ->middleware(['auth:sanctum', 'verify'])
            ->name('refresh');

        Route::post('/register', RegisterController::class)->name('register');
        Route::post('/token', TokenController::class)->name('token');
    });

```
