### Resynchronise all news posts

```php
tinker> NewsPost::syncAll()
```

### Reset usergroups cache

```php
tinker> app('groups')->resetCache()
```

### Reindex all beatmapsets for search

```sh
php artisan es:index-documents --types=beatmapsets --inplace
```