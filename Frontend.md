# Login
//TODO

# Navegación entre páginas
Cada página es un componente. La páginas se cargan en ```./frontend/index.html```. 

Cada componente tienen un v-if con el valor de la variable ```currentPage```. 

Ejemplo:
```jsx
<home v-if="currentPage == 'home'"></home>
<login v-if="currentPage == 'login'"></login>
```

Cuando el valor de ```currentPage``` el componente/página que se está mostrando desaparece y se muestra la nueva.

Para gestionar páginas protegidas (que solo puedes acceder si estás logado) utilizo:
- **variable user (de App.js)**: Esta variable es nula cuando el usuario no está logado
- **variable excludedPages**: Array con strings de la páginas que no requieren estar logado para acceder.
    ```jsx
    let excludedPages = [
    "home",
    "game",
    "login",
    "password-recover",
    "settings",
    "sound-settings",
    "connect-controller",
    "test-controller",
    "change-language",
    "waiting-room",
    "select-solo-duo",
    ];
    ```

Entonces utilizo un watch de ```currentPage``` y que te envía a la página de aviso de que tienes que logarte si el usuario no está logado (user == null) y la página no esté en la lista de páginas excluídas:
```jsx
currentPage: function (newPage, oldPage) {
    if (
        this.user == null &&
        !excludedPages.includes(newPage)
    ) {
        // Avisa al usuario que no está logado
        console.log("no hay sesión");
        this.currentPage = "login-warning";
    }
},

```

# Media Devices (micrófono)
## Funcionamiento
Cuando se carga la página se carga el script ``./src/js/media.js`` que guarda en ``window.mic`` un array de los micrófonos del ordenador.

Formato de window.mic:
```jsx
window.mic: [
    {
        label: "nombre del microfono",
        id: "id del microfono", 
    }
    ...
]
```

El id del micrófono sirve para:
- Probar tu micrófono (que lo que escucha el micrófono se escuche por los altavoces)
- Enviar stream de audio a el compañero en una partida

## Cambiar microfono
El micrófono se cambia en el componente ``sound-settings.js``, cuando se selecciona un micrófono nuevo se cambia el valor de mainMicId (en App.js) se pone el id del micrófono seleccionado.

```jsx
updateMainMic(e) {
    console.log("micro cambiado. id: " + e.target.value);
    app.mainMicId = e.target.value
},
```

## Microfono por defecto
La web necesita gestionar un micrófono por defecto para saber qué hacer cuando un usuario quiere jugar una partida (en la partida se usa el micrófono).

#### Usuario con al menos un micrófono
Para gestionar el micrófono por defecto hay que tener en cuenta dos cosas: 
- Si el usuario ha elegido micrófono en la página de configuración
- Si el usuario tiene, al menos, un micrófono (en window.mic)

Para poder asignar un micrófono por defecto el usuario debe tener al menos un micrófono y no haber seleccionado ningún micrófono (si no estaríamos sobreescribiendo su decisión)

Estas dos cosas las compruebo en el watch de currentPage (App.js)

```jsx
if (newPage == "select-solo-duo") {
	// Si el usuario no ha seleccionado un micrófono
	if (this.mainMicId==null) {
		console.error("mainmicid null");
		// Si el usuario tiene al menos un micrófono
		if (window?.mic[0] != undefined) {
			this.mainMicId = window.mic[0].id;
			console.error("mic defualt"+this.mainMicId);
		} else {
		  console.error("no tiene microfonos");
		}
	} else {
	  console.error("el usuario ha elegido un mic");
	}
}
```
Cuando el valor de ``currentPage`` cambia a "select-solo-duo" se ejecuta el código de arriba.
> "select-solo-duo" es a la página que te manda cuando le das al botón jugar.

Entonces, antes de que el usuario cree el peer, pedirá stream de audio con el id que tiene en ``mainMicId``.

#### Usuario sin micrófono
Si el usuario no tiene micrófono el valor de mainMicId será null, entonces, cuando se pide el stream de audio al usuario se comprueba si es nulo o no.

```jsx
// No tiene micrófono, envía un stream null
if (this.mainMicId == null) {
    window.stream = null  
    startClientPeer(data)  
// Si tiene micrófono coge el stream de audio
} else {
    startPeerStream(startClientPeer, data);
}
```

## Obtener stream de audio
Para obtener el stream de audio se utiliza la función ``startStream()`` en "/src/js/media.js" 
Que tiene estos parámetros:
- callback: Función de callback
- constraintMic
- constraintCam
- data: para simplepeer

### Que es una funcion de callback?  
En JavaScript se puede pasar por parámetro una función y ejecutarla en cualquier momento, esto es útil para funciones asíncronas donde queremos que se ejecute cuando termine la función asíncrona, por ejemplo, queremos que después de obtener el stream de audio se ejecute el código para establecer una conexión por Peer enviando el stream de audio.

constraintMic y constraintCam tienen esta estructura:
```jsx
{
	deviceId: { 
		exact: **micID o camID**
	},
};
```
Estas variables las utilizará getusermedia para obtener el stream del ID del micrófono y/o cámara proporcionados.
```jsx
getusermedia(
	{
		video: constraintCam,
		audio: constraintMic
	},
	function (err, stream) {
		if (err) {
			console.log(err);
		} else {
			window.stream = stream;
		}

	}
);
```

### Para probar micrófono
Para obtener el stream de audio para probar el micrófono (que lo que escucha el micrófono suene por tus altavoces) se llama a la función ``testMic(micID)`` en "/src/js/media.js" (esta función se llama desde el componente de settings de audio). Dicha función crea un constraint de micrófono con el id pasado por parámetro y llama a [startStream](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#obtener-stream-de-audio) pasándole como función de callback ``startTestMic()``.

En startMic() se comprueba si se está utilizando el micrófono, si no se está usando se cambia la fuente de audio de la etiqueta audio del componente de settings de audio y hace que se reproduzca el audio del micrófono, sino se quita el stream de audio de la etiqueta de audio.
```jsx

function startTestMic() {
	micButton = document.getElementById("micTest");
	if (micStarted) {
		console.log("turining OFF mic");
		micButton.innerHTML = "TEST MICROPHONE";
		if (audio) {
			//El que envia el audio
			window.stream.getAudioTracks().forEach(track => track.stop());
			window.stream = null;
			//el que recibe el audio
			audio.pause();
			audio.currentTime = 0;
			audio.srcObject = null;
			audio.reneg = false;
		}
	} else {
		audio = document.createElement('audio');
		console.log("turning ON mic");
		micButton.innerHTML = "STOP TEST";
		audio.controls = true;
		audio.autoplay = true;
		audio.srcObject = window.stream;
		video.srcObject = window.stream;

	}
	micStarted = !micStarted;
}
```

### Para enviar a traves de SimplePeer
[Una vez ambos jugadores están en una sala](https://github.com/davidcanogallardo/escape-game/wiki/Comunicaci%C3%B3n#cola), el servidor de node hará un emit llamado ``matchFound``. Al recibir el emit los usuarios debería iniciar el peer, pero antes necesitan el stream de audio, por lo tanto se llama a ``startPeerStream()`` ([dependiendo de si ha elegido un micrófono](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#cambiar-microfono) o la web [ha elegido uno por defecto](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#microfono-por-defecto). A esta función le pasaremos la función de callback que se ejecutará después de obtener el stream de audio y data que es la información que ha devuelto el servidor de node y necesitaremos después.

App.js
```jsx
socket.on("matchFound", function (data) {
// No tiene micrófono, envía un stream null
  if (app.mainMicId == null) {
    window.stream = null  
    startClientPeer(data)  
  // Si tiene micrófono coge el stream de audio
  } else {
    startPeerStream(startClientPeer, data);
  }
});
```

> En el else, startClientPeer es la [función de callback](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#que-es-una-funcion-de-callback=) y data es lo que ha devuelto el socket y necesitaremos en al función de callback.

Media.js
```jsx
function startPeerStream(callback, data) {
	var micID = window.mic[0].id;
	
	var constraintMic = {
		deviceId: { exact: micID },
	};

	startStream(callback, constraintMic, false, data)
}
```

La función llamará a [startStream](https://github.com/davidcanogallardo/escape-game/wiki/Frontend#obtener-stream-de-audio) y cuando tenga el stream de audio llamará al callback.


 