# Deployment dev
## 0. Requerimientos
- Servidor web (recomiendo XAMPP)
- PHP y composer
- nodejs
- docker (opcional)

## 1. Preparar entorno
- Clonar los repositorios de github en una carpeta
[https://github.com/davidcanogallardo/escape-game](https://github.com/davidcanogallardo/escape-game)
[https://github.com/davidcanogallardo/escape-game-backend](https://github.com/davidcanogallardo/escape-game-backend)

### Frontend y node
- Hacer ``npm i`` en ``/escape-game``
- Hacer ``npm i`` en ``/escape-game/server``
- Hacer una copia de ``.env.example.js`` llamada ``.env.js`` (Si no has hecho la copia antes)
  Solo hay dos variables de entorno:
   - nodeUrl: url de tu servidor de websocket. ejemplo: ``ws://localhost:3000``
   - apiUrl: url de tu backend. ejemplo: ``http://localhost:1111``

- Meter la carpeta en htdocs

- Reemplazar la ruta del backend en el archivo ComunicacionServidor@getRandomMap por la ruta de tu backend  
  this.axios.get('**ruta-api**/api/game/random-map/'+diff)
  ```jsx
  getRandomMap(diff, socket, players, io) {
    this.axios.get('http://localhost:1111/api/game/random-map/'+diff)
    ...
  };
  ```

### Backend
- Ejecutar ``run.bat`` o ``run.sh`` (según el SO)
- Ejecutar ``composer instal``

- Hacer una copia de ```.env.example``` llamada ``.env`` (Si no has hecho la copia antes)  
	Si vas levantar sin docker deja así el ``.env``:

	```jsx
	DB_HOST=127.0.0.1
	DB_USERNAME=<user de tu servidor de mysql>
	DB_PASSWORD=<pass de tu servidor de mysql>
	```

	> :warning: Si no usas docker necesitarás un servidor de mysql

	En cambio, si vas a usar docker/sail con el backend deja así el ``.env``:
	```jsx
	DB_HOST=mysql
	DB_USERNAME=sail
	DB_PASSWORD=password
	```
- Ejecutar (con Docker):
```bash
sudo ./vendor/bin/sail up -d
sudo ./vendor/bin/sail artisan storage:link
sudo ./vendor/bin/sail artisan key:generate
sudo ./vendor/bin/sail artisan migrate
sudo ./vendor/bin/sail artisan db:seed --class=LevelsSeeder
```

- O ejecutar (sin docker):
```bash
php artisan storage:link
php artisan key:generate
php artisan migrate
php db:seed --class=LevelsSeeder

```

> :warning: Si falla la conexión al backend [revisa el funcionamiento del CORS con Laravel](Backend.md#CORS)


## 2. Levantar servicios
### Levantar frontend
Encender el xampp

### Levantar node
Ejecutar ``npm start`` en ``/escape-game/server``.

### Levantar backend/api
Ejecutar:
```bash
php artisan serve --port=1111
```
# Deployment producción

## 0. Requerimientos
- PHP y composer
- nodejs
- docker

---

## 1. Preparar entorno

- Clonar los repositorios de github en una carpeta:

  [https://github.com/davidcanogallardo/escape-game](https://github.com/davidcanogallardo/escape-game)

  [https://github.com/davidcanogallardo/escape-game-backend](https://github.com/davidcanogallardo/escape-game-backend)


- Copiar fuera de la carpeta de frontend la carpeta “server”

- Y crear un directorio llamado nginx para el nginx proxy manager

**Resultado:**
![imgur](https://imgur.com/hgvwiva.png)

### Frontend
Hacer una copia de ``.env.example.js`` llamada ``.env.js``
Solo hay dos variables de entorno:
 - nodeUrl: url de tu servidor de websocket. ejemplo: ``ws://localhost:3000``
 - apiUrl: url de tu backend. ejemplo: ``http://localhost:1111``

> :warning: Estas urls se llamarán desde el cliente, por lo que en producción tienen que ser la rutas del dominio

### Node
Reemplazar la ruta del backend en el archivo ```./node/ComunicacionServidor@getRandomMap``` por la ruta de tu backend.

<!-- ```jsx -->
this.axios.get('**ruta-api**/api/game/random-map/'+diff)
<!-- ``` -->

Ejemplo:

```jsx
getRandomMap(diff, socket, players, io) {
    this.axios.get('http://localhost:1111/api/game/random-map/'+diff)
    ...
};
```

### 1.3. Backend
Ejecutar
```bash
composer install
```

Hacer una copia de ```.env.example``` llamada ``.env`` (Si no has hecho la copia antes)
```bash
cp .env.example .env
```

Y deja así las siguientes variables del ``.env``:
```jsx
DB_HOST=mysql
DB_USERNAME=sail
DB_PASSWORD=password
```

Si se utiliza una raspberry o un ordenador con procesador arm descomentar estas líneas del docker-compose.yml:
```
image: 'mysql/mysql-server:8.0-aarch64' 
image: arm64v8/phpmyadmin
```

Finalmente ejecutar:
```bash
sudo ./vendor/bin/sail up -d
sudo ./vendor/bin/sail artisan storage:link
sudo ./vendor/bin/sail artisan key:generate
sudo ./vendor/bin/sail artisan migrate
sudo ./vendor/bin/sail artisan db:seed --class=LevelsSeeder
```

> ⚠️ El storage:link suele fallar por permisos, si falla hay que hacer un chmod a la carpeta del backend

Si falla la conexión al backend [revisa el funcionamiento del CORS con Laravel](Backend.md#CORS)



## 2. Levantar contendores

### Crear contendor del frontend:

```bash
sudo docker run -d --name web -p 8080:80 --volume <frontend-dir>:/usr/local/apache2/htdocs/ httpd
```

Sustituyendo <frontend-dir> por el directorio donde esté el frontend



---

### Crear contendor del node:

Crear este dockerfile

```docker
FROM node:16
WORKDIR /usr/src/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied
# where available (npm@5+)
COPY package*.json ./

RUN npm install
# If you are building your code for production
# RUN npm ci --only=production

# Bundle app source
COPY . .

EXPOSE 3000
CMD [ "node", "server.js" ]
```

Y luego ejecutar:

```docker
docker build . -t node:node
docker run --name node -p 3000:3000 -d node:node
```

---

### Crear contendor del backend:

Ejecutar:

```bash
sudo ./vendor/bin/sail up -d
sudo ./vendor/bin/sail artisan storage:link
sudo ./vendor/bin/sail artisan key:generate
sudo ./vendor/bin/sail artisan migrate
```

---

### Crear contendor del NGINX Proxy Manager:

Crear docker-compose.yml con este contenido:

```docker
version: "3"
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      # These ports are in format <host-port>:<container-port>
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
      # Add any other Stream port you want to expose
      # - '21:21' # FTP

    # Uncomment the next line if you uncomment anything in the section
    # environment:
      # Uncomment this if you want to change the location of 
      # the SQLite DB file within the container
      # DB_SQLITE_FILE: "/data/database.sqlite"

      # Uncomment this if IPv6 is not enabled on your host
      # DISABLE_IPV6: 'true'

    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
```

Y luego ejecutar:

```bash
docker-compose up -d
```

Resultado:

- Front en: http://localhost:8080
- Back en: http://localhost:1111
- Node en: http://localhost:3000
- Nginx proxy manager en: [http://localhost:81](http://localhost:81)

### Configurar DNS dinámico:

Seguir este tuto: [https://www.youtube.com/watch?v=uhJ1zQIjujg](https://www.youtube.com/watch?v=uhJ1zQIjujg)

Y poner la ruta que dé duckdns en un registro CNAME en el DNS del dominio para

- www.nullpointer.cat
- api.nullpointer.cat
- node.nullpointer.cat

Con esto lograremos que las 3 zonas DNS apunten a la IP del servidor 

Finalmente instalar duckdns siguiendo el tutorial de su web: [https://www.duckdns.org/install.jsp](https://www.duckdns.org/install.jsp)

---

---

### Configurar nginx proxy manager

Ahora está todo configurado para que cuando se entre a una de las 3 zonas DNS redirija a la IP del servidor el siguiente paso es crear las redirecciones en nginx proxy manager para que, por ejemplo, al ir a [www.nullpointer.cat](http://www.nullpointer.cat) lleve a la página web.

Ir a:  
![Untitled](https://imgur.com/7zGTl35.png)

Crear un nuevo certificado con lets encrypt:  
![Untitled](https://imgur.com/7ETiQfB.png)

En domain names poner los 3 dominios para api, node y web y darle Test server reachability para comprobar que las rutas apunten al Nginx Proxy Manager:  

![Untitled](https://imgur.com/dqnDJP6.png)

Ahora hay que crear los proxy hosts en:

![Untitled](https://imgur.com/LH0ArLr.png)

![Untitled](https://imgur.com/yYIM650.png)

En todos los proxy host “Forward Hostname / IP” hay que poner la IP de la máquina. Probé con [localhost](http://localhost) pero creo que no me iba así que puse la IP.

Web conf:

![Untitled](https://imgur.com/5qbBxYk.png)
![Untitled](https://imgur.com/dIp3crX.png)

Api conf:

![Untitled](https://imgur.com/eZY9KCS.png)
![Untitled](https://imgur.com/iLPnF2I.png)

Node conf:

![Untitled](https://imgur.com/wmvXgQ1.png)
![Untitled](https://imgur.com/7wjXtYL.png)