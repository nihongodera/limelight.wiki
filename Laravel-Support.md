# Laravel Support

Limelight comes with a Laravel service provider and facade to make integrating Limelight into a Laravel 5 application a breeze.  
In Laravel's config/app.php file, add the service provider to the array with the 'providers' key.
```php
'Limelight\Providers\Laravel\LimelightServiceProvider'
```
For the facade, register it in the array with the key 'aliases'.
```php
'Limelight' => 'Limelight\Providers\Laravel\Limelight'
```
