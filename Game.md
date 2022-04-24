# Game

## Multiplayer

## Spawns
### Spawns de jugadores
Para generar los spawns tanto de jugadores como de objetos primero deberemos saber quien es el iniciador de la partida, esa informacion la tendremos con la variable isInitiator una vez sepamos eso haremos que le primer jugador genere los spawns de ambos jugadores.

Con esto guardamos en una variable todos los spawns del juego.

```this.spawns = this.map.objects[0].objects;```

Los spawns contienen tanto spawns de objetos como la mesa y el cofre como el de los jugadores por eso deberemos filtrarlos y almacenar el de los jugadores que es lo que nos interesa, también nos interesa separar los spawns del primer jugador y el segundo, para ello tenemos la siguiente función.

``` 
playerFilter(spawns, player) {
    return spawns.name == "player" && spawns.properties[0].value  == this;
}
```
Esta función solo necesita un parametro y es el numero del jugador del cual queremos recibir sus spawns, después la función se encarga de recorrer el array de spawns y devolverte solo los del jugador que le hayas indicado de la siguiente manera.

```
this.spawnsP1 = this.spawns.filter(this.playerFilter,1);
this.spawnsP2 = this.spawns.filter(this.playerFilter,2);
```

Con esas dos lineas estamos almacenando los spawns de ambos jugadores por separado, le estamos diciendo que del array de spawns que es this.spawns filtre solo los del primer jugador y después los del segundo.

Una vez tengamos los spawns de ambos jugadores como queremos que el spawn del jugador sea aleatorio entre sus posiblidades craremos un numero aleatoriamente en base a la longitud de el array de spawns.

```this.randpos = Phaser.Math.Between(0, this.spawnsP1.length-1);```

### Spawns de objetos

Para los objetos primero he creado un array en el que almacenaremos los spawns

```this.spawnsObjects = [];```

A continuación tenemos un bucle en base al numero de la leyenda para que cree tantos objetos como salas del juego.

```
for (let i = 1; i <= this.map.objects[2].objects[0].properties[0].value; i++) {
    this.spawnsObjects[i-1] = this.spawns.filter(this.challengeFilter,i);
                
}
```
Esta variable en el for es el número de la leyenda.

```this.map.objects[2].objects[0].properties[0].value;```

Ahora en el bucle estamos almacenando lo siguiente.

```this.spawnsObjects[i-1] = this.spawns.filter(this.challengeFilter,i);```

En el array de spawns que hemos creado antes estamos guardando en la posicion i-1 los spawns de los objetos filtrados por su propio numero de la leyenda, los objetos tienen almacenado en que posición de la leyenda estan. por eso si la leyenda es 2 el bucle solo se hara 2 veces por lo tanto filtrara en base a i.

```
challengeFilter(spawns, challenge) {
    return spawns.name == "object" && spawns.properties[0].value == this;
}
```
De la misma manera que el filtro de los jugadores, esta función recorre un array y devolviendo los spawns solo de objetos y con el numero de la leyenda que le hayamos mandado. asi tendriamos almacenados en un array los spawns de todos los objetos.









