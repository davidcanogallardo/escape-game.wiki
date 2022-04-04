# Deployment dev
## 1. Preparar entorno
- Clonar los repositorios de github en una carpeta
[https://github.com/davidcanogallardo/escape-game](https://github.com/davidcanogallardo/escape-game)
[https://github.com/davidcanogallardo/escape-game-backend](https://github.com/davidcanogallardo/escape-game-backend)

- Hacer ``npm i`` en ``/escape-game``
- Hacer ``npm i`` en ``/escape-game/server``
- Ejecutar ``run.bat`` o ``run.sh`` (según el SO)


## 2. Levantar servicios
### Levantar frontend
Meterlo en htdocs.

### Levantar node
Ejecutar ``npm start`` en ``/escape-game/server``.

### Levantar backend/api
Si vas levantar sin docker deja así el ``.env``:

```jsx
DB_HOST=127.0.0.1
DB_USERNAME=<user de tu mysql>
DB_PASSWORD=<pass de tu mysql>
```

> Si no usas docker necesitarás un servidor de mysql

En cambio, si vas a usar docker/sail con el backend deja así el ``.env``:
```jsx
DB_HOST=mysql
DB_USERNAME=sail
DB_PASSWORD=password
```

Si falla la conexión al backend [revisa el funcionamiento del CORS con Laravel](Backend.md#CORS)

# Deployment producción

## 0. Instalar portainer (opcional)

Instalar portainer para ver los contenedor es una interfaz gráfica: 

[Instalación portainer](https://docs.portainer.io/v/ce-2.9/start/install/server/docker/linux)

---

## 1. Preparar entorno

Clonar los repositorios de github en una carpeta:

[https://github.com/davidcanogallardo/escape-game](https://github.com/davidcanogallardo/escape-game)

[https://github.com/davidcanogallardo/escape-game-backend](https://github.com/davidcanogallardo/escape-game-backend)

Como las últimas versiones no tienen el juego funcional utilizo esto:

[https://drive.google.com/file/d/1FZwtR6vNAWX1n8RwTsaPQMYribsFZuCs/view?usp=sharing](https://drive.google.com/file/d/1FZwtR6vNAWX1n8RwTsaPQMYribsFZuCs/view?usp=sharing)

Copiar fuera de la carpeta de frontend la carpeta “server”

Y crear un directorio llamado nginx para el nginx proxy manager

**Resultado:**
![imgur](https://imgur.com/hgvwiva.png)


En el front hay que cambiar las rutas del backend y del node backend en el archivo 

En App.js cambiar a ``api.nullpointer.cat``:

![Untitled](https://imgur.com/99aP285.png)

En index.html cambiar a ``wss://node.nullpointer.cat``:

![Untitled](https://imgur.com/WegLacD.png)

**Si Linux se pone pesao con los permisos hay que hacer un chmod con las carpetas del proyecto.**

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

Antes de hacer nada hay que ejecturar lo siguiente el directorio del backend:

```bash
composer install
cp .env.example .env
```

Dejar estas variables del ``.env`` así:

```bash
DB_HOST=mysql
DB_USERNAME=sail
DB_PASSWORD=password
```

Si se utiliza una raspberry o un ordenador con procesador arm descomentar estas líneas del docker-compose.yml:
```
image: 'mysql/mysql-server:8.0-aarch64' 
image: arm64v8/phpmyadmin
```


Finalmente, levantar el backend con:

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