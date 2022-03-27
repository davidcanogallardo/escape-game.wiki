# AUTH
## POST /api/login

Función backend: AuthController.php@login()

Función frontend: App.js@login()

Datos petición:

- email: String
- password: String

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
	data: {
		all: {
			created_at: "2022-03-03T23:39:15.000000Z"
			email: "a@a.aa"
			email_verified_at: null
			id: 7
			name: "a"
			profile_photo: "{\"iconBG\":\"white\",\"icon\":\"user\",\"iconColor\":\"grey\"}"
			updated_at: "2022-03-13T19:29:32.000000Z"
		}, // Fila del usuario en la BD
		friendList: [
            {
                id: int, 
                name: String
                profile_photo: {
                    iconBG: String
                    icon: String
                    iconColor: String
                }
            } 
            ...
        ],
		name: String, // Nombre de usuario
		photo: {
            iconBG: String
            icon: String
            iconColor: String
        }, // Objeto con la conf de la foto de perfil
		requests [{id: int, name: String} ...], // Peticiones de amistad
		token: String // Token del ususario para volver a iniciar sesion
	}
}
```

### TODOs

- [x] Logarte con tu nombre de usuario

## POST /api/register

Función backend: AuthController.php@register()

Función frontend: App.js@signup()

Datos peticion:

- name: String
- email: String
- password: String
- confirm_password: String

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
	data: {
		name: String // Nombre de usuario
		token: String // Token del ususario para volver a iniciar sesion
	}
}
```

### TODOs

- [ ] Validar mail al registrarse
- [ ] Comprobar que el usuario no esté cogido ya
- [ ] Minimo de caracteres en la contraseña (frontend y backend)

# USER
## PUT /api/user/friend-request

Funcionamiento:

Cuando un usuario envía una solicitud de amistad a un usuario el backend busca el id del usuario al se quiere enviar la solicitud y si lo encuentra crear una fila friend_resquests donde **requester_id** es quien envía la solicitud y **addressee_id** es a quien va dirigida

Función backend: UserController.php@sendRequest()

Función frontend: App.js@sendFriendRequest()

Datos peticion:

- addressee_name: Nombre de usuario al que agregar

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
}
```

### TODOs

- [x] Dar feedback al usuario (en el frontedn) cuando el servidor responda a la petición
- [ ] Escribir bien el nombre de la tabla de la base de datos: friend_resquests -> friend_requests
- [ ] Comprobar que no se haya enviado ya una solicitud de amistad igual
- [ ] Comprobar que no sean ya amigos
- [ ] Comprobar que no se esté enviando solicitud a sí mismo
- [ ] Comprobar que no al usuario al que envías solicitud no te haya enviado una a ti antes

## PUT /api/user/handle-request/{friend}/{response}

Funcionamiento:

Si aceptas la solcitud se inserta una fila en friend_lists y se borra la fila en friend_resquests, sino solo se borra la fila en friend_resquests

Función backend: UserController.php@handleFriendRequest($friend, $response)

Función frontend: App.js@handleFriendRequest()

Datos peticion:

- {friend}: Nombre de usuario al que aceptas/deniegas la solicitud de amistad
- {response}: boolean | Si aceptas o deniegas la solicitud de amistad

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
}
```

### TODOs

- [ ] Cambiar el nombre de la función del frontend de friendRequest() a handleRequest()
- [ ] Comprobar que el usuario exista
- [ ] Comprobar que ese usuario haya enviado una solicitud al usuario que acepta / deniega
- [x] Devolver información al frontend con $this->handleResponse) y que borre la notificación


## PUT /user/game/{level}/{time}

Función backend: UserController.php@addGame($level, $time)

Función frontend: App.js@addGame()

Datos peticion:

- {level}: **ID** del nivel
- {time}: int | Tiempo en segundos

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
}
```

### TODOs

- [ ] Pensar cosas que le falten a la petición

## PUT /user/update/photo

Función backend: UserController.php@updatePhoto()

Función frontend: App.js@updatePhoto()

Datos peticion:

- photo: {currentBG: String, currentIcon: String, currentIconColor: String}

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
}
```

### TODOs

- [ ] Comprobar se haya enviado una foto de perfil válida (en el backend)

## GET /api/user/notification

Funcionamiento:

Devuelve los usuarios que hayan enviado una solicitud de amistad al id del usuario que hace la consulta. Mediante window.setInterval se llamada esta función cada X segundos al logarte o al recargar la página si estás logado (App.js - mounted()) para que recibir nuevas peticiones de amistad.

Función backend: UserController.php@getNotification()

Función frontend: App.js@getNotification()

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
	data: {
		requests: [{id: id, name: String}...]
	}
}
```

### TODOs

- [ ] Comprobar se haya enviado una foto de perfil válida (en el backend)

## GET /api/user/friendlist

Función backend: UserController.php@getFriendList()

Función frontend: App.js@getFriendList()

Datos respuesta:

```jsx
{
	success: boolean,
	message: String,
	data: {
		query: [{id: id, name: String}...]
	}
}
```

## GET /api/user/userinfo/{id}

Función Backend: UserController.php@getUserInfo()  
Funcion FrontEnd: App.js@getUserInfo()

Datos peticion:

- {id}: int | id del usuario del que quieres obtener información.

Datos Respuesta:

```jsx
{
    "success": boolean,
    "data": {
        "requests": [
            {
                "id": int,
                "name": String,
                "profile_photo": {
                    iconBG: String
                    icon: String
                    iconColor: String
                }
            }
        ]
    },
    "message": String
}
```

## GET /api/user/history/

Funcion backend: UserController@getGameHistory()  
Funcion frontend:

Datos Peticion:

- {name}: String | Nombre del usuario que queremos obtener el historial.

Datos Respuesta:

```jsx
{
    "success": boolean,
    "data": {
        "requests": [
            {
                "id": int,
                "user": int,
                "level": int,
                "time": int
            }
        ]
    },
    "message": String
}

```

### TODOs

- [ ] Cambiar la ruta de api a /api/user/friendlist
- [ ] Cambiar el nombre de la funcion en el backend de friendList a getFriendList o algo así
- [ ] Cambiar la peticion de post a get (en api.php)


# GAME
## GET /api/game/ranking

Función backend: UserController.php@getRanking()

Función frontend: App.js@getRankingData()

Datos respuesta:

```jsx
{
easy: {
    ranking_alls:
        [
            {
                avgScore: int,
                name: String,
                user: int //id en la BD
            }
            ...
        ]

    ranking_dailies:
        [
            {
                avgScore: int,
                name: String,
                user: int //id en la BD
            }
            ...
        ]

    ranking_weeklies:
        [
            {
                avgScore: int,
                name: String,
                user: int //id en la BD
            }
            ...
        ]
},
medium: {}, //lo mismo que arriba
hard: {}, //lo mismo que arriba
}
```

### TODOs

- [ ] Pensar cosas que le falten a la petición

## GET /api/game/random-map/{difficulty}

Funcionamiento:

Al llamar a la función **getRandomMap()** del **Game.js** hace la petición **/api/getmaps/{diff}** al servidor y devuelve los **ids de los mapas** con la dificultad que le especifiques

Función backend: GameController.php@getRandomMap()  
Función frontend: Game.js@getRandomMap()

Datos petición:

- {difficulty}: Dificultad de los mapas que deseas

Datos respuesta:

```
[
    {
        "id": 6,
        "name": "1-1",
        "difficulty": "easy",
        "nChallenge": 1,
        "created_at": "2022-03-24 19:22:10",
        "updated_at": "2022-03-24 19:22:10"
    },
    {
        "id": 7,
        "name": "1-2",
        "difficulty": "easy",
        "nChallenge": 1,
        "created_at": "2022-03-24 19:22:10",
        "updated_at": "2022-03-24 19:22:10"
    }
]
```

### TODOs

- [x] Posibilidad de hacer que devuelva todos los datos del mapa no solo el id?
