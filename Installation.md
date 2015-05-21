# Getting started

Package requires **PHP 5.4+** and works with **Laravel 5+**.


1. Require the package in your `composer.json`:
    ```
        "require": {
            ...
            "sofa/eloquence": "~0.4@dev",
            ...
        },

    ```

2. Add `Eloquence` trait to the model - it's entry point for other extensions and is required for them to work.
3. Add other traits, that you want to use.
4. Add `Sofa\Eloquence\ServiceProvider` to your `config/app.php` providers array - it will register the `Mutator` as a service in the IoC Container as well as factories on the `Builder` class.
