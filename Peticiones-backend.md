# 1. AUTH
## 1.1. POST /api/login

**Función backend**: AuthController.php@login()

**Función frontend**: App.js@login()

Datos petición:

- email: String
- password: String

**Datos respuesta:**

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

### 1.1.1. TODOs

- [x] Logarte con tu nombre de usuario

## 1.2. POST /api/register

**Función backend**: AuthController.php@register()

**Función frontend**: App.js@signup()

Datos peticion:

- name: String
- email: String
- password: String
- confirm_password: String

**Datos respuesta:**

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

### 1.2.1. TODOs

- [ ] Validar mail al registrarse
- [ ] Comprobar que el usuario no esté cogido ya
- [ ] Minimo de caracteres en la contraseña (frontend y backend)

# 2. USER
## 2.1. PUT /api/user/friend-request

Funcionamiento:

Cuando un usuario envía una solicitud de amistad a un usuario el backend busca el id del usuario al se quiere enviar la solicitud y si lo encuentra crear una fila friend_resquests donde **requester_id** es quien envía la solicitud y **addressee_id** es a quien va dirigida

**Función backend**: UserController.php@sendRequest()

**Función frontend**: App.js@sendFriendRequest()

Datos peticion:

- addressee_name: Nombre de usuario al que agregar

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
}
```

### 2.1.1. TODOs

- [x] Dar feedback al usuario (en el frontedn) cuando el servidor responda a la petición
- [ ] Escribir bien el nombre de la tabla de la base de datos: friend_resquests -> friend_requests
- [ ] Comprobar que no se haya enviado ya una solicitud de amistad igual
- [ ] Comprobar que no sean ya amigos
- [ ] Comprobar que no se esté enviando solicitud a sí mismo
- [ ] Comprobar que no al usuario al que envías solicitud no te haya enviado una a ti antes

## 2.2. PUT /api/user/handle-request/{friend}/{response}

Funcionamiento:

Si aceptas la solcitud se inserta una fila en friend_lists y se borra la fila en friend_resquests, sino solo se borra la fila en friend_resquests

**Función backend**: UserController.php@handleFriendRequest($friend, $response)

**Función frontend**: App.js@handleFriendRequest()

Datos peticion:

- {friend}: Nombre de usuario al que aceptas/deniegas la solicitud de amistad
- {response}: boolean | Si aceptas o deniegas la solicitud de amistad

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
}
```

### 2.2.1. TODOs

- [ ] Cambiar el nombre de la función del frontend de friendRequest() a handleRequest()
- [ ] Comprobar que el usuario exista
- [ ] Comprobar que ese usuario haya enviado una solicitud al usuario que acepta / deniega
- [x] Devolver información al frontend con $this->handleResponse() y que borre la notificación


## 2.3. PUT /user/game/{level}/{time}

**Función backend**: UserController.php@addGame($level, $time)

**Función frontend**: App.js@addGame()

Datos peticion:

- {level}: **ID** del nivel
- {time}: int | Tiempo en segundos

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
	data: {
		requests: [
            "avgScore": int | Puntuación media en el ranking
            "score": int | Puntuación de la partida
        ]
	}
}
```

### 2.3.1. TODOs

- [ ] Pensar cosas que le falten a la petición

## 2.4. PUT /user/update/photo

**Función backend**: UserController.php@updatePhoto()

**Función frontend**: App.js@updatePhoto()

Datos peticion:

- photo: {currentBG: String, currentIcon: String, currentIconColor: String}

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
}
```

### 2.4.1. TODOs

- [ ] Comprobar se haya enviado una foto de perfil válida (en el backend)

## 2.5. GET /api/user/notification-list

Funcionamiento:

Devuelve los usuarios que hayan enviado una solicitud de amistad al id del usuario que hace la consulta. Mediante window.setInterval se llamada esta función cada X segundos al logarte o al recargar la página si estás logado (App.js - mounted()) para que recibir nuevas peticiones de amistad.

**Función backend**: UserController.php@getNotificationList()

**Función frontend**: App.js@getNotificationList()

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
	data: {
		requests: [{id: id, name: String}...]
	}
}
```

### 2.5.1. TODOs

- [ ] Comprobar se haya enviado una foto de perfil válida (en el backend)

## 2.6. GET /api/user/friend-list

**Función backend**: UserController.php@getFriendList()

**Función frontend**: App.js@getFriendList()

**Datos respuesta:**

```jsx
{
	success: boolean,
	message: String,
	data: {
		query: [{id: id, name: String}...]
	}
}
```

## 2.7. GET /api/user/userinfo/{id}

**Función backend**: UserController.php@getUserInfo()  
Funcion FrontEnd: App.js@getUserInfo()

Datos peticion:

- {id}: int | id del usuario del que quieres obtener información.

**Datos respuesta:**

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

## 2.8. GET /api/user/history/

Funcion backend: UserController@getUserHistory()  
Funcion frontend: App@getUserHistory()

**Datos respuesta:**

```jsx
{
    "success": boolean,
    "data": {
        "history": [
            {
                "difficulty": String, //Dificultad del nivel que jugaron
                "name": String, //Usuario con el que ha jugado
                "score": int
            }
            ...
        ]
    },
    "message": String
}

```

<!-- ### 2.8.1. TODOs -->

## 2.9. PUT /user/history/{partner}/{level}/{score}
**Funcionamiento**:
Cuando se termina una partida y los dos jugadores están logados, el jugador iniciador, enviará un petición al servidor para añadir al historial de ambos usuarios.

**Función backend**: UserController@addGame2()  
**Función frontend**: App@updateHistory(partner, levelId, score)

Datos peticion:
- {partner}: Nombre de usuario del compañero
- {level}: Nivel que han jugado (id)
- {score}: Puntuación de la partida

**Datos respuesta:**

```jsx
{
    "success": boolean,
    "data": {
        // Devuelve la fila que se ha creado en la tabla games
        'user': int,
        'partner': int,
        'level': int,
        'score': int,
    },
    "message": String
}
```

### 2.9.1. TODOs

# 3. GAME 
## 3.1. GET /api/game/ranking

**Función backend**: UserController.php@getRanking()
**Función frontend**: App.js@getRankingData()

**Datos respuesta:**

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

### 3.1.1. TODOs

- [ ] Pensar cosas que le falten a la petición

## 3.2. GET /api/game/random-map/{difficulty}

Funcionamiento:

Al llamar a la función **getRandomMap()** del **Game.js** hace la petición **/api/getmaps/{diff}** al servidor y devuelve los **ids de los mapas** con la dificultad que le especifiques

**Función backend**: GameController.php@getRandomMap()  
**Función frontend**: Game.js@getRandomMap()

Datos petición:

- {difficulty}: Dificultad de los mapas que deseas

**Datos respuesta:**

```jsx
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

### 3.2.1. TODOs

- [x] Posibilidad de hacer que devuelva todos los datos del mapa no solo el id?


## 3.3. GET /api/getScore/{time}/{nChallanges}
Funcionamiento:
Cuando se termina una partida, para calcular la puntuación, se necesita el tiempo y el número de retos de la partida. Con esta información se hace una petición a esta ruta que devuelve la puntuación de la partida.

**Función backend**: UserController.php@calcPoints()  
**Función frontend**: EndGameScene.js@getServerScore()

Datos petición:

- {time}: Tiempo que ha durado la partida
- {nChallanges}: Número de retos de la partida

**Datos respuesta:**

```jsx
devuelve directamente la puntuación
```

Ejemplo:
```jsx
433.33
```