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

- Spawns de los jugadores.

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

 Al final almacenamos la lista de escenas que tendra el juego.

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


### Enviar spawns

Ahora que tenemos todos los spawns generados en la variable spawns podremos enviarlos al servidor de la siguiente manera.

```socket.emit("spawns", spawns);```

Esto le enviara al servidor mediante socket los spawns bajo el nombre "spawns".

Ahora en el servidor le indicaremos que cuando lo reciba haga un emit de los spawns para que el segundo jugador los pueda recibir.

```
socket.on("spawns", (spawns) => {
    console.log("spawns server");
    socket.in(socket.room.id).emit("getSpawns",spawns);
});
```

Ahora recibiremos los spawns desde el Main.js y los almacenaremos en el game con el nombre de objectsForGuest.

```
socket.on("getSpawns", (spawns) => {
  //Comprobar que los cofres de la escena se han creado
  if (this.scene.getScene("game").chest=="") {
    this.scene.getScene("game").objectsForGuest = spawns
  } else if(this.scene.getScene("game").chest!=""){
    this.scene.getScene("game").placeItems(spawns)
  }
})
```

### Poner los objetos en el juego

Para colocar los objetos en el juego tenemos la funcion placeItems esta funcion recibe por parametro los spawns y los coloca.
```
placeItems(spawns){
    console.log(spawns);
    //spawn jugadores
    this.gamesList = spawns.gamesList;
    this.playersGroup.children.entries[0].x = spawns.players.p1.x
    this.playersGroup.children.entries[0].y = spawns.players.p1.y

    this.playersGroup.children.entries[1].x = spawns.players.p2.x
    this.playersGroup.children.entries[1].y = spawns.players.p2.y

    //asignar los spawns de los cofres
    for (let i = 0; i < spawns.objects.chest.length; i++) {
        this.chest[i].x = spawns.objects.chest[i].x;
        this.chest[i].y = spawns.objects.chest[i].y;
        this.chest[i].challenge = spawns.objects.chest[i].challenge;
    }

    // asignar los spawns de las mesas
    for (let i = 0; i < spawns.objects.table.length; i++) {
        this.table[i].x = spawns.objects.table[i].x
        this.table[i].y = spawns.objects.table[i].y
        this.table[i].challenge = spawns.objects.table[i].challenge
        this.tableCollider[i].x = this.table[i].x;
        this.tableCollider[i].y = this.table[i].y;
    }

    //generar las escenas del segundo jugador con las contraseñas 
    for (let i = 0; i < spawns.gamesList.length; i++) {
        if (!this.isInitiator) {
            this.game.scene.add(spawns.gamesList[i]+i+"_helper",eval("new "+spawns.gamesList[i]+"("+i+",'helper','easy',"+JSON.stringify(spawns.objects.chest[i].password)+")"))
            this.game.scene.add(spawns.gamesList[i]+i+"_challenge",eval("new "+spawns.gamesList[i]+"("+i+",'challenge','easy',"+JSON.stringify(spawns.objects.table[i].password)+")"))
            this.loadedScenes.push(spawns.gamesList[i]+i+"_helper");
            this.loadedScenes.push(spawns.gamesList[i]+i+"_challenge");
            console.error(this.map);
        }
    }
}
```

Primero guardamos las lista de las escenas en una variable this.gamesList para usarla después. Ahora le diremos que coloque al jugador 1 y al jugador 2 en las coordenadas que hemos generado antes.

```
//jugador 1
this.playersGroup.children.entries[0].x = spawns.players.p1.x
this.playersGroup.children.entries[0].y = spawns.players.p1.y

//jugador 2
this.playersGroup.children.entries[1].x = spawns.players.p2.x
this.playersGroup.children.entries[1].y = spawns.players.p2.y
```

Ahora colocaremos todos los cofres y todas las mesas con 2 bucles.

```
//asignar los spawns de los cofres
for (let i = 0; i < spawns.objects.chest.length; i++) {
    this.chest[i].x = spawns.objects.chest[i].x;
    this.chest[i].y = spawns.objects.chest[i].y;
    this.chest[i].challenge = spawns.objects.chest[i].challenge;
}
```
Con este bucle estamos recorriendo todos los spawns del cofre y estamos creando un cofre en cada spawn y asignandole un numero de challenge al final.

```
// asignar los spawns de las mesas
for (let i = 0; i < spawns.objects.table.length; i++) {
    this.table[i].x = spawns.objects.table[i].x
    this.table[i].y = spawns.objects.table[i].y
    this.table[i].challenge = spawns.objects.table[i].challenge
    this.tableCollider[i].x = this.table[i].x;
    this.tableCollider[i].y = this.table[i].y;
}
```

Con este estamos haciendo lo mismo que con el cofre solo que añadiendo sus collider al final.

## Escenas

De la misma manera que generamos los spawns desde el iniciador lo haremos con las escenas con isInitiator, después deberemos crear dos variables en las que almacenarmos las escenas una para el retador y otra para el ayudante.

```
this.helper = [];
this.challenge = []
``` 

Ahora como queremos crear 2 escenas por cada paso en la leyenda deberemos hacer un bucle con este y generar las escenas.

```
for (let i = 0; i < this.map.objects[2].objects[0].properties[0].value; i++) {
    console.log("leyenda", this.map.objects[2].objects[0].properties);
    this.gamesList.push(this.gamesAvailable[Math.floor(Math.random()*this.gamesAvailable.length)]);
    this.game.scene.add(this.gamesList[i]+i+"_helper",eval("new "+this.gamesList[i]+"("+i+",'helper','"+this.diff+"')"))
    this.game.scene.add(this.gamesList[i]+i+"_challenge",eval("new "+this.gamesList[i]+"("+i+",'challenge','"+this.diff+"')"))
    this.loadedScenes.push(this.gamesList[i]+i+"_helper")
    this.loadedScenes.push(this.gamesList[i]+i+"_challenge")
}
```

Primero almacenamos el minijuego que contendra la escena eligiendolo aleatoriamente de la lista.

```this.gamesList.push(this.gamesAvailable[Math.floor(Math.random()*this.gamesAvailable.length)]);```

Ahora añadiremos a la lista de escenas la escena con el nombre "this.gamesList[i]" el numero de la leyenda "i" y el tipo ya sea "_helper" o _challenge", y la crearemos con un eval que generara la escena en el constructor de esta junto a la dificultad que sera this.diff.

```
this.game.scene.add(this.gamesList[i]+i+"_helper",eval("new "+this.gamesList[i]+"("+i+",'helper','"+this.diff+"')"))
this.game.scene.add(this.gamesList[i]+i+"_challenge",eval("new "+this.gamesList[i]+"("+i+",'challenge','"+this.diff+"')"))
```

Por ultimo la guardaremos en la lista de escenas cargadas para poder eliminarlas al terminar la partida.
```
this.loadedScenes.push(this.gamesList[i]+i+"_helper")
this.loadedScenes.push(this.gamesList[i]+i+"_challenge")
```

Ahora deberemos almacenar los nombres de los escenarios y hacer comprobaciones segun el tipo de minijuego.

```
for (let i = 0; i < this.map.objects[2].objects[0].properties[0].value; i++) {
    spawns.objects.table[i].type = this.gamesList[i]
    spawns.objects.chest[i].type = this.gamesList[i]
    if (this.gamesList[i] == "PasswordMGScene") {
        spawns.objects.table[i].password = this.game.scene.keys[this.gamesList[i]+i+"_challenge"].getPassword()
        spawns.objects.chest[i].password = this.game.scene.keys[this.gamesList[i]+i+"_challenge"].getPassword()
    }
    
}
```

Como vemos hacemos un bucle con e numero de la leyenda que usaremos para almacenar en cada cofre y cada mesa el tipo de minijuego en .type.

```
spawns.objects.table[i].type = this.gamesList[i]
spawns.objects.chest[i].type = this.gamesList[i]
```

La primera comprobacion es que en caso de que el juego sea el de introducir una contraseña que se almacene la contraseña en una variable dentro del cofre o dentro de la mesa.

```
if (this.gamesList[i] == "PasswordMGScene") {
    spawns.objects.table[i].password = this.game.scene.keys[this.gamesList[i]+i+"_challenge"].getPassword()
    spawns.objects.chest[i].password = this.game.scene.keys[this.gamesList[i]+i+"_challenge"].getPassword()
}
```

Ahora nos iremos a la función **placeItems** en la cual tendremos un apartado para generar las contraseñas del segundo jugador ya que este asignara la contraseña en base a la que ha generado el primer jugador.

```
//generar las escenas del segundo jugador con las contraseñas 
for (let i = 0; i < spawns.gamesList.length; i++) {
    if (!this.isInitiator) {
        this.game.scene.add(spawns.gamesList[i]+i+"_helper",eval("new "+spawns.gamesList[i]+"("+i+",'helper','easy',"+JSON.stringify(spawns.objects.chest[i].password)+")"))
        this.game.scene.add(spawns.gamesList[i]+i+"_challenge",eval("new "+spawns.gamesList[i]+"("+i+",'challenge','easy',"+JSON.stringify(spawns.objects.table[i].password)+")"))
        this.loadedScenes.push(spawns.gamesList[i]+i+"_helper");
        this.loadedScenes.push(spawns.gamesList[i]+i+"_challenge");
        console.error(this.map);
    }
}
```
Esta funcion genera las escenas del segundo jugador eso lo sabemos por el !this.isInitiator, añade la escena con el mismo formato de antes, la difrenencia es que añade la contraseña en el constructor para que el constructor la asigne a la escena y que ambos jugadores tengan la misma.

Por ultimo para que a la hora de interactura con un cofre y una mesa esta muestre la escena que le hemos asignado utilizaremos lo siguiente.

- Cofre

```
//Cofre
this.physics.add.overlap(player.playerCollider, this.chest, function (player, chest) {
    if(chest.y < player.y){
        that.player.setDepth(10);
    } else {
        that.player.setDepth(0);
    }
    if(eKey.isDown && that.canDoPuzzle){
        that.scene.pause();
        that.scene.launch(that.gamesList[chest.challenge-1]+(chest.challenge-1)+"_helper");
        that.activeScene = that.gamesList[chest.challenge-1]+(chest.challenge-1)+"_helper";
        that.buttonActive = false;
    }

    if(that.buttonActive && that.canDoPuzzle){
        that.scene.pause();
        that.scene.launch(that.gamesList[chest.challenge-1]+(chest.challenge-1)+"_helper");
        that.activeScene = that.gamesList[chest.challenge-1]+(chest.challenge-1)+"_helper";
        that.buttonActive = false;
    }

});
```

- Mesa

```
//Mesa
this.physics.add.overlap(player.playerCollider, this.table, function (player,table) {
    if(table.y < player.y){
        that.player.setDepth(10);
    } else {
        that.player.setDepth(0);
    }
    if (eKey.isDown && that.canDoPuzzle) {
        that.scene.pause();
        that.scene.launch(that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge");
        that.activeScene = that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge";
        
    }

    if(that.buttonActive && that.canDoPuzzle){
        that.scene.pause();
        that.scene.launch(that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge");
        that.activeScene = that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge";
        that.buttonActive = false;
    }
});
```

Como vemos lo que hace cada bloque es que a la hora de interactura con una mesa o un cofre este ejecute la escena en base a la informacion del objeto con el que estemos interactuando, cogemos el challenge del objeto ya sea una mesa o un cofre y le restamos 1 para obtener la escena que tiene que ejecutar.

```
if (eKey.isDown && that.canDoPuzzle) {
    that.scene.pause();
    that.scene.launch(that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge");
    that.activeScene = that.gamesList[table.challenge-1]+(table.challenge-1)+"_challenge";
    
}
```
