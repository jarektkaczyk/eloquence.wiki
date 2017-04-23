# Getting started

Package requires **PHP 5.6.4+ (v5.3|5.4)** / PHP 5.5.9+ (v5.1|5.2) / PHP 5.4+ (v0.4) and works with **Laravel 5+**.


1. Require the package in your `composer.json`:
    ```
        "require": {
            "sofa/eloquence": "~5.4", // for Laravel 5.4.*

            // OR
            "sofa/eloquence": "~5.3", // for Laravel 5.3.*
            
            // OR
            "sofa/eloquence": "~5.2", // for Laravel 5.2.*
            
            // OR
            "sofa/eloquence": "~5.1", // for Laravel 5.1.*
            
            // OR
            "sofa/eloquence": "~0.4", // for Laravel 5.0.*
            ...
        },

    ```

2. Add `Eloquence` trait to the model - it's entry point for other extensions and is required for them to work.
3. Add other traits, that you want to use.
4. Add `Sofa\Eloquence\ServiceProvider` to your `config/app.php` providers array - it will register the `Mutator` as a service in the IoC Container as well as factories on the `Builder` class.
