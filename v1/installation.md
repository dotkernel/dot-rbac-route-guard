# Installation

## Requirements

- PHP 8.3, 8.4, 8.5 or 8.6.
- A Mezzio application that pipes `Mezzio\Router\Middleware\RouteMiddleware` before the middleware of this package. Without it, the request has no `RouteResult`, and `RbacGuardMiddleware` lets every request continue.
- `dotkernel/dot-rbac`, configured with roles and permissions. Configure it before you use this package.
- A PSR-11 container that accepts a factory for each service key, for example Laminas Service Manager.

Composer installs these versions of the main requirements:

| Package | Versions |
| --- | --- |
| `dotkernel/dot-authentication` | 2.8.0 or newer 2.x, 3.x |
| `dotkernel/dot-authorization` | 3.9.0 or newer 3.x, 4.x |
| `dotkernel/dot-event` | 4.5.0 or newer 4.x, 5.x |
| `dotkernel/dot-rbac` | 4.3.0 or newer 4.x, 5.x |
| `mezzio/mezzio-router` | 3.20 or newer 3.x, 4.3 or newer 4.x |
| `mezzio/mezzio-template` | 2.13.0 or newer 2.x, 3.1 or newer 3.x |

`dotkernel/dot-event` 4.x and `dotkernel/dot-rbac` 4.x still require `laminas/laminas-servicemanager`.
With `dotkernel/dot-event` 5 and `dotkernel/dot-rbac` 5, Composer does not install it.

## Install the package

Run this command in the root directory of your project:

```shell
composer require dotkernel/dot-rbac-route-guard
```

Composer also installs `dotkernel/dot-rbac`.

## Register the ConfigProvider

Add the `ConfigProvider` of the package to `config/config.php`:

```php
$aggregator = new ConfigAggregator([
    // ...
    Dot\Rbac\ConfigProvider::class,
    Dot\Rbac\Route\Guard\ConfigProvider::class,
    // ...
]);
```

The `ConfigProvider` registers the factories of the middleware, the options and the plugin managers.
It also adds the default `dot_authorization` keys.

Then [configure the guards](configuration.md) and [add the middleware to the pipeline](updating-pipeline.md).
