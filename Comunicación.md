
## Chat

### Comunicación desde el frontend
La comunicación con el servidor de Node en el frontend se hace desde el archivo ```chat-client.js``` en ```/src/js/chat-client.js``` dicho archivo tiene estos atributos:
- sender: Usuario que envía el mensaje
- receiver: Usuario que recibirá el mensaje

Los siguiente métodos:
- connect(): Informa al servidor que este usuario puede recibir mensajes
- setReceiver(): Cambia el valor de receiver
- sendMessage(text): Envía el mensaje de texto pasado por parámetro al receiver
- append(params): //TODO

Y escuchará a los siguientes emits:
- newMessage: El usuario ha recibido un mensaje

En App.js se almacenarán estas variables relacionadas con el chat:
- friendChat


### Comunicación desde el backend

### Cómo se almacenan los chats


### Conectar usuario al servidor (cliente)
Para informar al servidor de Node que un usuario se ha conectado y puede recibir mensajes se llama a la función ``connect()`` de ``chat-client.js`` haciendo un emit "chatUserConnect" enviando el nombre de usuario:
```jsx
function connect() {
  console.log("conectado a socket server");
  console.log("socket",socket);
  socket.connect();
  sender = app.user.username
  socket.emit("chatUserConnect", sender);
}
```
> sender es una variable de chat-client en la que se almacena el nombre de usuario


### Conectar usuario al servidor (servidor)
Cuando el cliente envía el emit "chatUserConnect" se llama a la función ``connectUserToChat(username, socket)``. 

```jsx
socket.on("chatUserConnect", (username) => {
    this.connectUserToChat(username, socket);
});
```

```jsx
connectUserToChat(username, socket){
    this.chatUsers[username] = socket.id
    console.log(`New user `+ username);
    console.log(this.chatUsers);
}
```
La función ``connectUserToChat`` guardará el nombre de usuario y su id de socket (necesario para que otro usuario pueda enviarle un mensaje) en un objecto, donde la llave es el nombre de usuario y el valor su id de socket:
```jsx
var chatUsers = {
    "nombre usuario":"socket id"
}
```
De esta manera cuando otro usuario quiera enviar un mensaje a un usuario consultará la variable ``chatUsers`` mediante el nombre de usuario con el que se quiere comunicar y, en el caso que el usuario esté conectado, le devolverá su id de socket para enviarle un mensaje.

```jsx
this.io.to(socketId).emit("newMessage", data)
```

### Enviar un mensaje a otro jugador
Para enviar un mensaje hay que entrar al chat de un jugador. El componente de chat, al crearse, llama a la función ``setReceiver(username)`` de ``chat-client.js`` para establecer el nombre de usuario al que enviará mensajes:

Componente chat:
```jsx
created() {
    setReceiver(this.friend.name)
}
```

chat-client.js:
```jsx
function setReceiver(name) {
  receiver = name
}
```

Cuando el usuario quiera enviar un mensaje llamará a la función ``sendMessage(text)``. Dicha función hará un emit a "sendChatMessage" enviando la siguiente información:

```jsx
{
    "users": {
        sender, //Nombre de usuario del que envía el mensaje
        receiver //Nombre de usuario del que recibirá el mensaje
    }, 
    "message": message 
}
```

Cuando el emit llegue al servidor, si puede enviar el mensaje, el servidor avisará al usuario que ha hecho el emit (el que ha enviado el mensaje)  mediante un callback. Cuando el usuario reciba la respuesta añadirá el mensaje al chat.

Una vez haya avisado al primer usuario el servidor hará un emit a "newMessage" dirigido al segundo usuario:
```jsx
if (success) {
    let socketId = this.chatUsers[data.users.receiver]
    this.io.to(socketId).emit("newMessage", data)
}
```



## Peer 

## Cola 
Para iniciar el proceso de cola, el jugador tiene que buscar partida, cuando le da a buscar partida emite un evento al servidor para poner al jugador en cola.

> Boton de buscar partida en vue/components/select-solo-duo.js    

Una vez el jugador esta en cola se queda esperando a que otro jugador con la misma dificultad entre en la cola.

Una vez hay dos jugadores en la cola, el servidor inicia el proceso de crear una sala de socket e introducir ambos jugadores en la sala.

### Funcionamiento de la cola:
Dentro del servidor tenemos una estructura de cola que es un objeto con tres arrays, una para cada dificultad:
```js
this.queue = {
    easy: [],
    medium: [],
    hard: []
}
```
Cuando se recibe el emit de 'startQueue' se llama a la funcion manageQueue que se encarga de introducir a los jugadores en cola y emparejar a los jugadores.  
Cuando un jugador busca partida y no hay nadie en cola se establece como host de la sala e iniciador. (La sala pasa a llamarse por su ID).

Lo que hace el servidor es coger la dificultad que se le pasa por los eventos y comprueba si en la cola de dicha dificultad hay algun jugador:
```js
if(this.queue[diff].length==0){
    // Host
    // Crear Jugador
    // Crear Sala
    // Unir Host a la sala   
} else{
    // Guest
    // Crear Jugador
    // Unir Jugador a la sala
    // Emit partida encontrada
    //Vaciar cola.
}
```
Si no hay ningun jugador en cola este primer jugador sera el host de la partida, esto es necesario para el peer y la creacion del juego.
Lo primero que se hace es crear a un jugador:
```js
    const player = {
        id: socket.id,
        username: user,
        x: 100, // Posicion por defecto
        y: 250, // Posicion por defecto
        initiator: true, // Iniciador para peer
        diff: diff // Dificultad para crear la configuracion del juego
    }
```
Una vez se ha creado el jugador se crea el nombre de la sala con el ID del socket del jugador:
```js
let roomName = "Room_"+socket.id;
```
Cuando se ha creado el nombre se une al jugador a la sala:
```js
socket.join(roomName);
```
Ahora que el jugador esta en una sala se recoge la sala para añadirle atributos:
```js
    var _room = this.io.sockets.adapter.rooms.get(roomName);
    socket.room = _room; 
    socket.room.countEndZone = 0; // Numero de jugadores en la zona final
    socket.room.id = roomName; // Guarda el nombre de la sala
```
Por ultimo se guarda al jugador en la cola correspondiente:
```js
    this.queue[player.diff].push(player);
```






Una vez estan los dos jugadores dentro de la sala de socket el servidor envia un emit a todos los jugadores de la sala para que comienzen con el emparejamiento de Peer.

Cuando finaliza el emparejamiento, desde peer se hace un emit de un evento al servidor para que cambie a la pantalla del juego.

### Eventos
* Empezar cola:
  * Fichero: vue/components/select-solo-duo.js
  * Funcion: searchSolo()
  * Emit: startQueue
    *   Data: `["username", "dificultad"]`
    *   Destinatario: Servidor
  * Se recibe en: server/ComunicacionServidor.js
    * linea: 25
  
* Partida Encontrada:
  * Fichero: server/ComunicacionServidor.js
  * Funcion: manageQueue()
  * linea: 140
  * Emit: matchFound
    * Data: [{jugador1},{jugador2}]
    * Destinatario: Jugadores dentro de la sala de socket.
    * Se recibe en: vue/App.js
    * Linea: 12

## Multiplayer