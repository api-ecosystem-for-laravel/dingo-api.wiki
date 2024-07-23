## Force HTTPS Url Generation
Put the following at the bottom of the map function of your RouteServiceProvider.php

```php
app('Dingo\Api\Routing\UrlGenerator')->forceScheme('https'); 
```

[← Known Issues](https://github.com/api-ecosystem-for-laravel/dingo-api/wiki/Known-Issues) | [Ongoing Work →](https://github.com/api-ecosystem-for-laravel/dingo-api/wiki/Ongoing-Work)
