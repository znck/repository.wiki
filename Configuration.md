The package does not require any configuration though you could override everything.

### Available configurations options:
- **`base_repository`** Base repository class, should be a subclass of `Znck\Repositories\Repository`. Default: `Znck\Repositories\Repository::class`
- **`error_method`** A method name on `Illuminate\Database\Eloquent\Model` instance to get errors. 
    - If the model is using `\Znck\Plug\Eloquent\Traits\SelfValidating` from [znck/plug](https://github.com/znck/plug) package, there is nothing to do here, it can get errors without any configuration.
    - If the model supports `getErrors` method and returns a message bag (`\Illuminate\Contracts\Support\MessageBag`), then you are good to go.

- **`errors`** An array of the class name which would be thrown in the event of any error.
    - `errors.create`: Error storing new entry.
    - `errors.update`: Error updating existing entry.
    - `errors.delete`: Error deleting an entry. 
    - `errors.fallback`: If repository cannot detect kind of error. 

### Overriding defaults:
Create a file `config/repository.php` with following content.

```php
<?php return [
  'base_repository' => Znck\Repositories\Repository::class,

  'error_method' => 'getErrors',

  'errors' => [
     'create' => Znck\Repositories\Exception\StoreResourceFailedException::class,
     'update' => Znck\Repositories\Exception\UpdateResourceFailedException::class,
     'delete' => Znck\Repositories\Exception\DeleteResourceFailedException::class,
     'fallback' => Znck\Repositories\Exception\ResourceFailedException::class,
  ],
];
```

[&larr; Installation](https://github.com/znck/repository/wiki/Installation) | [Creating Repositories &rarr;](https://github.com/znck/repository/wiki/Creating-Repositories)