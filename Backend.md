# CORS
No tengo ni idea de cómo va el CORS con Laravel, lo máximo que he conseguido es que acepte peticiones por el puerto 80 con el XAMPP. 

He tocado esto:
- .env:
```bash
APP_URL=http://localhost
SESSION_DOMAIN=http://localhost
SANCTUM_STATEFUL_DOMAINS=http://localhost
```
- app/Http/Middleware/Cors.php:
```php
//Url a la que se le dará acceso en las peticiones
->header("Access-Control-Allow-Origin", 'http://localhost')
```

