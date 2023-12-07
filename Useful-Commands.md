### Resynchronise all news posts

```php
tinker> NewsPost::syncAll()
```

### Reset usergroups cache

```php
tinker> app('groups')->resetCache()
```

### Reindex all beatmapsets for search

```shell
php artisan es:index-documents --types=beatmapsets --inplace
```

### Reindex all artist tracks/beatmapsets/posts/users (the ones in main es instance) for search

```shell
php artisan es:index-documents --inplace
```

Remove `--inplace` parameter to create new index instead.

Available `--types` option:
- `artist_tracks`
- `beatmapsets`
- `posts`
- `users`
Multiple types can be specified separated by comma.