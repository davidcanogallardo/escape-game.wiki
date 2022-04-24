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
Esta función necesita dos parametros, el array a recorrer y el numero en este caso del jugador del cual queremos los spawns, entonces la funcion empezara a recorrer el array en busca de los spawns del jugador con el numero que le hayamos enviado.

```
this.spawnsP1 = this.spawns.filter(this.playerFilter,1);
this.spawnsP2 = this.spawns.filter(this.playerFilter,2);
```

Con esas dos lineas estamos almacenando los spawns de ambos jugadores por separado, le estamos diciendo que del array de spawns que es this.spawns filtre solo los del primer jugador y después los del segundo.

Una vez tengamos los spawns de ambos jugadores como queremos que el spawn del jugador sea aleatorio entre sus posiblidades craremos un numero aleatorio en base a la longitud de el array de spawns.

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
De la misma manera que el filtro de los jugadores, esta función recorre un array devolviendo los spawns solo de objetos y con el numero de la leyenda que le hayamos mandado. asi tendriamos almacenados en un array los spawns de todos los objetos filtrados por sus leyendas.

Ahora teniendo los spawns de los jugadores y de los objetos crearemos una variable que contiene todos los spawns de una manera ordenada.

```
var spawns = {
    "players":{
         "p1": {
             "x":this.spawnsP1[this.randpos].x,
             "y":this.spawnsP1[this.randpos].y
          },
          "p2": {
              "x":this.spawnsP2[this.randpos].x,
              "y":this.spawnsP2[this.randpos].y
           }
     },
     "objects":{
         "table": [],
                    
         "chest": []
     },
     "gamesList": this.gamesList
}
```

Ahora veremos lo que contiene cada parte de esta variable 

- Spawns de los jugadores
En players guardaremos los spawns de ambos jugadores en p1 y p2, dentro de cada p guadaremos sus cordenadas x e y, los spawns de los jugadores los almacenamos directamente porque ya los tenemos.
``` 
"players":{
    "p1": {
        "x":this.spawnsP1[this.randpos].x,
        "y":this.spawnsP1[this.randpos].y
     },
     "p2": {
         "x":this.spawnsP2[this.randpos].x,
         "y":this.spawnsP2[this.randpos].y
     }
},
``` 
- Spawns de objetos 
Aqui guardaremos por separados los spawns de las mesas y los spawns de los cofres, se guardaran en table y en chest.

```
"objects":{
    "table": [],
    
    "chest": []
},
``` 
- Tipo de juego

 Al final almacenamos la lista de juegos que tenemos en la variable gamesList.

```"gamesList": this.gamesList```

Ahora nos queda almacenar los spawns de las mesas y los cofres por separado por lo tanto utilizando el array de objetos que hemos creado antes haremos un foreach.

```
this.spawnsObjects.forEach(element => {
    this.tablesFilter = element.filter(this.objectFilterPlayer,1);
    this.chestsFilter = element.filter(this.objectFilterPlayer,2);
    var randTable = Phaser.Math.Between(0, this.tablesFilter.length-1);
    var randChest = Phaser.Math.Between(0, this.chestsFilter.length-1);
    var table = {
        x: this.tablesFilter[randTable].x,
        y: this.tablesFilter[randTable].y,
        challenge: this.tablesFilter[randTable].properties[0].value
    }
    var chest = {
        x: this.chestsFilter[randChest].x,
        y: this.chestsFilter[randChest].y,
        challenge: this.chestsFilter[randChest].properties[0].value
    }
    spawns.objects.table.push(table);
    spawns.objects.chest.push(chest);
});
``` 

Ahora explicare cada parte.

- Filtrar objetos por mesas y cofres
Primero he filtrado los objetos por mesas y cofres en base a su numero de jugador, los objetos tienen una propiedad player que almacenan para que jugador són 1 para las mesas y 2 para los jugadores de esta manera utilizando una funcion filtro como las anteriores filtramos.

```
this.tablesFilter = element.filter(this.objectFilterPlayer,1);
this.chestsFilter = element.filter(this.objectFilterPlayer,2);
```

Como veis la funcion recibe el array de objetos y el numero del jugador, con el 1 conseguiremos las mesas y con el 2 la de los cofres.

```
objectFilterPlayer(spawns, player) {
    return spawns.properties[1].name == "player" && spawns.properties[1].value  == this;
}
```

Ahora como queremos que la poscion de los cofres y las mesas también sea aleatoria creamos un numero aleatorio en base al rango de posibles posiciones tanto para la mesa comoel cofre.
```
var randTable = Phaser.Math.Between(0, this.tablesFilter.length-1);
var randChest = Phaser.Math.Between(0, this.chestsFilter.length-1);
```

- Almacenar mesa y cofre y guardarlo en la variable spawns

Ahora creamos dos variables para enviar con un mejor formato las posiciones de nuestras mesas y cofres para almacenarlas en los spawns.

Aqui guardamos en table las coordenadas x e y junto a el challenge (leyenda) de la mesa filtrada y randomizada.
```
var table = {
    x: this.tablesFilter[randTable].x,
    y: this.tablesFilter[randTable].y,
    challenge: this.tablesFilter[randTable].properties[0].value
}
```

Aqui guardamos en chest la coordenadas x e y junto al challenge (leyenda) del cofre filtrado y randomizado.
```
var chest = {
    x: this.chestsFilter[randChest].x,
    y: this.chestsFilter[randChest].y,
    challenge: this.chestsFilter[randChest].properties[0].value
}
```

una vez hecho esto guardamos en spawns.table el table todos los spawns de las mesas y en spawns.chest todos los spawns de los cofres.

```
spawns.objects.table.push(table);
spawns.objects.chest.push(chest);
``` 
















