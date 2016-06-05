To install this package you will need:
- Laravel 5.1+ or Lumen 5.1+
- PHP 7.0+

You must then modify your `composer.json` file and run composer update to include the latest version of the package in your project.

```json
"require": {
    "znck/repository": "0.2.*@dev"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require znck/repository:0.2.x@dev
```

> At this time the package is still in a developmental stage and as such does not have a stable release. You may need to set your `minimum-stability` to `dev`.

## Laravel
Optionally you could register `RepositoryServiceProvider`. Open `config/app.php` and register the required service provider above your application providers.

```php
'providers' => [
    Znck\Repositories\RespositoryServiceProvider::class
]
```

## Lumen

No requirements.  
  
  
[Configuration &rarr;](https://github.com/znck/repository/wiki/Configuration)