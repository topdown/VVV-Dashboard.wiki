The cache system caches Hosts, loaded themes and plugins, update check for VVV Dashboard and New Feature list for 24 hours by default.

These times are changeable for themes, plugins and hosts.
Simply edit these lines in `{VVV}/www/default/dashboard-custom.php`
```php
define( 'VVV_DASH_THEMES_TTL', 86400 );
define( 'VVV_DASH_PLUGINS_TTL', 86400 );
define( 'VVV_DASH_HOSTS_TTL', 86400 );
```

You can purge the cache with these buttons in the dashboard
![](https://raw.githubusercontent.com/topdown/VVV-Dashboard/develop/screenshots/purge-caches.png)
