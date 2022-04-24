# Game

## Multiplayer

## Spawns

Para generar los spawns tanto de jugadores como de objetos primero deberemos saber quien es el iniciador de la partida, esa informacion la tendremos con la variable isInitiator una vez sepamos eso haremos que le primer jugador genere los spawns de ambos jugadores.

Con esto guardamos en una variable todos los spawns del juego.

```this.spawns = this.map.objects[0].objects;```


