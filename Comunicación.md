
## Chat
### Comunicación desde el frontend
La comunicación con el servidor de Node en el frontend se hace desde el archivo ```chat-client.js``` en ```/src/js/chat-client.js``` dicho archivo tiene estos atributos:
- **sender**: Usuario que envía el mensaje
- **receiver**: Usuario que recibirá el mensaje

Los siguiente métodos:
- **connect()**: Informa al servidor que este usuario puede recibir mensajes
- **setReceiver()**: Cambia el valor de receiver
- **sendMessage(text)**: Envía el mensaje de texto pasado por parámetro al receiver
- **append(params)**: Cambia el valor de lastMessage por el que pasa por parámetro

Y escuchará a los siguientes emits:
- **newMessage**: El usuario ha recibido un mensaje
El emit devuelve lo siguiente:
```jsx
data = {
    message: "", //Mensaje recibido,
    users: {
        receiver: "", //Usuario que va a recibir el mensaje
        sender: "" //Usuario que ha enviado el mensaje
    }
}
```


En App.js se guarda un objeto "chat" que almacenará variables relacionadas con el chat:
- **currentOpenChat**: Cuando abres un chat esta variable tendrá la información del usuario del chat que has abierto
- **chats**: Por cada usuario se guarda un array con los mensajes del chat. La llave es un nombre de usuario y el valor el array de mensajes
- **lastMessage**: Último mensaje enviado/recibido
- **messagesunread**: Booleano para avisar si hay mensajes sin leer, para mostrar en el home  
![Imgur](https://imgur.com/azQlPNW.png)
- **friendsUnread**: Array de usuarios que te han enviado mensaje para mostrar un icono de no leído.  
![Imgur](https://imgur.com/Iu6QPEC.png)


### Comunicación desde el backend
El backend escucha los siguientes emits:
- **chatUserConnect**: Cuando un usuario inicia sesión envía este emit para avisar al servidor que puede recibir mensajes. En el servidor se almacena un objeto donde la llave es el nombre de usuario y el id de socket es el valor.
```jsx
let chatUsers = {
    username1: socketId
    username2: socketId
    username3: socketId
}
```

Al emit se envía:
```jsx
username: "" //Nombre de usuario 
```

- **sendChatMessage**: Cuando un usuario envía un mensaje hace este emit enviando el nombre de usuario, luego el servidor busca el **socketId** en ``chatUsers``` para poder enviarle el mensaje.
```jsx
this.io.to(socketId).emit("newMessage", data)
```

Al emit se envía:
```jsx
{
    "users": {
        sender, //Nombre de usuario del que envía el mensaje
        receiver //Nombre de usuario del que recibirá el mensaje
    }, 
    "message": message //Mensaje que quiere enviar
}
```

> Cada usuario conectado al servidor de socket tiene un Id que permite que le envíes emits a ese usuario es específico.

### Cómo se almacenan los chats
#### Formato de un mensaje
Cada mensaje es un objeto con los siguientes valores:
```jsx
message: {
    message: "", 
    sender: "", //Quien ha enviado el mensaje
    time: "", //Hora en la que se ha enviado el mensaje
}
```
> Sender tendrá los valores "user" o "friend", y sirven para, al renderizar el chat, distinguir de quién es el mensaje. "user" es un mensaje tuyo y "friend" es un mensaje de la otra persona.                            
![Imgur](https://imgur.com/LKDgvfx.png)

#### Funcionamiento lastMessage
lastMessage es una variable que sirve para actualizar el chat cuando se envía/recibe un mensaje. El componente de chat genera el chat a partir de ``chat.chats[usuario]`` si esta variable se actualiza (por ejemplo, llega un mensaje nuevo) el chat no volverá a actualizarse hasta que vuelvas a renderizar el componente, por eso se pasa esta variable al chat al renderizarlo:
```html
<chat 
    v-if="modalOpen == 'chat'" 
    v-on:open-modal="modalOpen = $event"
    :friend="chat.currentOpenChat"
    :user="user.username"
    :lastmessage="chat.lastMessage"> <!-- se envía el último mensaje -->
</chat>
```
Y, dentro del componente, cuando la variable se actualiza se añade el mensaje de chat: 
```jsx
watch: {
    lastmessage: function (newM, old) {
        console.log("watcher last")
        this.messages.push(newM);
    }
},
```

#### Recibir un mensaje
Cada vez que se recibe un mensaje (emit newMessage en chat-client.js) si el que ha enviado el mensaje no está en la lista de chats se crea un array vacío:
```jsx
if (!app.chat.chats[data.users.sender]) {
  app.chat.chats[data.users.sender] = []
}
```

Luego se añade el mensaje al chat:
```jsx
app.chat.chats[data.users.sender].push(data2)
```

Y se actualiza el newMessage llamando a la función append:
```jsx
append(data2)

function append(params) {
  app.chat.lastMessage = params
}
```


#### Enviar un mensaje
Cuando se envía un mensaje (emit sendChatMessage en chat-client.js@sendMessage) ese emit devolverá una respuesta, si el servidor dice que se ha podido enviar el mensaje se añade el mensaje al chat.

Si el chat con ese usuario no existe, se crea:
```jsx
if(!app.chat.chats[receiver]) {
    app.chat.chats[receiver] = []
}
```

Luego se guarda el mensaje en el chat y se actualiza lastMessage:
```jsx
app.chat.chats[receiver].push(data)
append(data)
```


### Conectar usuario al servidor (cliente)
Para informar al servidor de socket que un usuario se ha conectado y puede recibir mensajes se llama a la función ``connect()`` de ``chat-client.js`` haciendo un emit "chatUserConnect" enviando el nombre de usuario:
```jsx
function connect() {
  console.log("conectado a socket server");
  console.log("socket",socket);
  socket.connect();
  sender = app.user.username
  socket.emit("chatUserConnect", sender);
}
```

Cuando el usuario inicia sesión en App.js@login() se llama a connect() y cuando la página se recarga y el usuario está logado se llamada en App.js@mounted().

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
La función ``connectUserToChat`` guardará el nombre de usuario y su id de socket en el objeto ``chatUsers``.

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

Cuando el usuario quiera enviar un mensaje llamará a la función ``sendMessage(text)``. Dicha función hará un emit a "sendChatMessage".

Cuando el emit llegue al servidor, si puede enviar el mensaje, el servidor avisará al usuario que ha hecho el emit (el que ha enviado el mensaje)  mediante un callback. Cuando el usuario reciba la respuesta añadirá el mensaje al chat.

Una vez haya avisado al primer usuario el servidor hará un emit a "newMessage" dirigido al segundo usuario:
```jsx
if (success) {
    let socketId = this.chatUsers[data.users.receiver]
    this.io.to(socketId).emit("newMessage", data)
}
```

## Peer 
[Una vez tenemos el stream de audio](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#para-enviar-a-trav%C3%A9s-de-simplepeer) nos situamos en App.js@startClientPeer() donde se iterarán los jugadores que están en data y se creerá un peer como iniciador o no dependiendo si el jugador es iniciador o no.
```jsx
let players = data[0];
players.forEach((player) => {
//Peer iniciador
if (socket.id == player.id && player.initiator) {
  peer = new Peer({
	initiator: true,
	trickle: false,
	stream: window.stream,
	config: { iceServers: [{urls: "turn:openrelay.metered.ca:80", username: "openrelayproject", credential: "openrelayproject",},{urls: "turn:openrelay.metered.ca:443",username: "openrelayproject",credential: "openrelayproject",}] },
  });
  peerClient = new PeerClient(peer, true, socket);
  peerClient.connection();
  window.peer = peerClient;
//Peer no iniciador
} else {
  guestPeer = new Peer({
	initiator: false,
	trickle: false,
	stream: window.stream,
	config: { iceServers: [{urls: "turn:openrelay.metered.ca:80", username: "openrelayproject", credential: "openrelayproject",},{urls: "turn:openrelay.metered.ca:443",username: "openrelayproject",credential: "openrelayproject",}] },
  });
  guestPeerClient = new PeerClient(guestPeer, false, socket);
  guestPeerClient.connection();
  window.guest = guestPeerClient;
}
});
```
> ⚠️ En este código solo se creará un Peer

Con el peer creado se hará una instancia de PeerClient pasándole:
- El peer
- Si es iniciador o no
- El socket

```jsx
//Iniciador
peerClient = new PeerClient(peer, true, socket);
//No iniciador
guestPeerClient = new PeerClient(guestPeer, false, socket);
```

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