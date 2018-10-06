First of all you need to create a symbolic link for the storage directory using the artisan command

```
php artisan storage:link
```

Then in any view you can access your image through url helper like this.

```
url('storage/avatars/image.png');
```

Источник: https://stackoverflow.com/a/49297102