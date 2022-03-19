# 0. Instalar portainer (opcional)

Instalar portainer para ver los contenedor es una interfaz gráfica: 

[https://docs.portainer.io/v/ce-2.9/start/install/server/docker/linux](https://docs.portainer.io/v/ce-2.9/start/install/server/docker/linux)

---

---

# 1. Preparar entorno

Clonar los repositorios de github en una carpeta

[https://github.com/davidcanogallardo/escape-game](https://github.com/davidcanogallardo/escape-game)

[https://github.com/davidcanogallardo/escape-game-backend](https://github.com/davidcanogallardo/escape-game-backend)

Como las últimas versiones no tienen el juego funcional utilizo esto:

[https://drive.google.com/file/d/1FZwtR6vNAWX1n8RwTsaPQMYribsFZuCs/view?usp=sharing](https://drive.google.com/file/d/1FZwtR6vNAWX1n8RwTsaPQMYribsFZuCs/view?usp=sharing)

Copiar fuera de la carpeta de frontend la carpeta “server”

Y crear un directorio llamado nginx para el nginx proxy manager

Resultado:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f06c28ec-564f-4eea-8c8f-7b397b1c5f85/Untitled.png)

En el front hay que cambiar las rutas del backend y del node

backend en el archivo App.js:

node en el archivo index.html:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9a21a330-19ff-4a4a-8d91-cf0eac115218/Untitled.png)

# 2. Levantar contendores

## Crear contendor del frontend:

```bash
sudo docker run -d --name web -p 8080:80 --volume <frontend-dir>:/usr/local/apache2/htdocs/ httpd
```

Sustituyendo <frontend-dir> por el directorio donde esté el frontend

---

---

## Crear contendor del node:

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

EXPOSE 8080
CMD [ "node", "server.js" ]
```

Y luego ejecutar:

```docker
docker build . -t node:node
docker run --name node -p 3000:8080 -d node:node
```

---

---

## Crear contendor del backend:

Antes de hacer nada hay que ejecturar lo siguiente el directorio del backend:

```bash
composer install
cp .env.example .env
```

Y cambiar los parámetros del .env a:

```bash
DB_HOST=mysql
DB_USERNAME=sail
DB_PASSWORD=password
```

Finalmente, levantar el backend con:

```
sudo ./vendor/bin/sail up -d
sudo ./vendor/bin/sail artisan storage:link
sudo ./vendor/bin/sail artisan key:generate
sudo ./vendor/bin/sail artisan migrate
```

---

---

## Crear contendor del backend:

Crear docker-compose.yml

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

## Configurar DNS dinámico:

Seguir este tuto: [https://www.youtube.com/watch?v=uhJ1zQIjujg](https://www.youtube.com/watch?v=uhJ1zQIjujg)

Y poner la ruta que dé duckdns en un registro CNAME en el DNS del dominio para

- www.nullpointer.cat
- api.nullpointer.cat
- node.nullpointer.cat

Con esto lograremos que las 3 zonas DNS apunten a la IP del servidor 

Finalmente instalar duckdns siguiendo el tutorial de su web: [https://www.duckdns.org/install.jsp](https://www.duckdns.org/install.jsp)

---

---

## Configurar nginx proxy manager

Ahora está todo configurado para que cuando se entre a una de las 3 zonas DNS redirija a la IP del servidor el siguiente paso es crear las redirecciones en nginx proxy manager para que, por ejemplo, al ir a [www.nullpointer.cat](http://www.nullpointer.cat) lleve a la página web.

Ir a:

Crear un nuevo certificado con lets encrypt

En domain names poner los 3 dominios para api, node y web y darle Test server reachability para comprobar que 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bab225ba-6d19-4f19-aafe-f67069823cbb/Untitled.png)

Ahora hay que crear los proxy hosts en:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e7534e32-2acc-47dc-be2f-d08d976526dc/Untitled.png)

# →

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e731ad76-481d-4143-9da1-2a81a3cb296c/Untitled.png)

En todos los proxy host “Forward Hostname / IP” hay que poner la IP de la máquina. Probé con [localhost](http://localhost) pero creo que no me iba así que puse la IP.

Web conf:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e8c4f9c0-2361-47c2-bfb7-546a308aeafa/Untitled.png)

Api conf:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/58648c7e-4c25-42d6-9c43-ca03b0d05b36/Untitled.png)

Node conf:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d23d7d8f-a7f6-43ca-ae65-ead7b0a989b1/Untitled.png)