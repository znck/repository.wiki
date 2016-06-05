A repository should be created by subclassing `Znck\Repositories\Repository`. 

### Creating a repository:
Assuming the users model be `App\User`, create a file `app/Repositories/UserRepository.php` with following contents.

```php
<?php namespace App\Repositories;

use App\User;
use Znck\Repositories\Repository;

class UserRepository extends Repository {
    protected $model = User::class;
}
```

Creating this enables all querying functions but `create`, `update` and `delete` should be implemented.

```php
    public function create(array $attributes) {
         return User::create($attributes);
    }

    public function update(array $attributes, $user) {
         $user->update();
         return $user;
    }

    public function delete($user) {
         return $user->delete();
    }
```

### Creating a repository with `artisan`:
The repository creation could be even simpler with `artisan`. This requires `Znck\Repositories\RepositoryServiceProvider` should be registered.

- To create repository for `App\User`:
```
artisan make:repository User
```

Or create repository `App\Repositories\UserRepository` and it would detect model class `App\User`:
```
artisan make:repository UserRepository
```

Both would create file `app/Repositories/UserRepository.php`

```php
<?php namespace App\Repositories;

use App\User;
use Znck\Repositories\Repository as Repository;
use Znck\Repositories\Exceptions\UnimplementedException;

/**
 * @method User find(string $id)
 */
class UserRepository extends Repository
{
    /**
     * Class name of the Eloquent model.
     *
     * @return string
     */
    protected $model = User::class; 

    /**
     * Booting repository.
     *
     * @return void
     */
    protected function boot () {
        // Boot up - Add a criteria or something else.
    }

    /**
     * Create resource with given attributes.
     *
     * @param array $attributes
     *
     * @return User
     */
    public function create(array $attributes)
    {
        throw new UnimplementedException("Implement create method.");
    }

    /**
     * Delete resource.
     *
     * @param string|int|User $id
     *
     * @return bool
     */
    public function delete($id)
    {
        throw new UnimplementedException("Implement delete method.");
    }

    /**
     * Update resource with given attributes.
     *
     * @param array $attributes
     * @param string|int|User $id
     *
     * @return User
     */
    public function update(array $attributes, $id)
    {
        throw new UnimplementedException("Implement update method.");
    }
}
```

- To create repository for `App\Models\User`
```
artisan make:repository Models/User
```

Or create repository `App\Repositories\Models\User` and it would detect model class `App\Models\User`:
```
artisan make:repository Models/UserRepository
```

Both would create file `app/Repositories/Models/UserRepository.php`.


> **Note:** If the model class does not exist, then repository would have `FIXME:` comment with detected model class.


[&larr; Configuration](https://github.com/znck/repository/wiki/Configuration) | [Querying Database &rarr;](https://github.com/znck/repository/wiki/Querying-Database)