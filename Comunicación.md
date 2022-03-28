
## Chat

## Peer 

## Cola 
Para iniciar el proceso de cola, el jugador tiene que buscar partida, cuando le da a buscar partida emite un evento al servidor para poner al jugador en cola.

Una vez el jugador esta en cola se queda esperando a que otro jugador con la misma dificultad entre en la cola.

Una vez hay dos jugadores en la cola, el servidor inicia el proceso de crear una sala de socket e introducir ambos jugadores en la sala.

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