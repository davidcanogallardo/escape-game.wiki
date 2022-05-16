# Variables de entorno
Para un deploy de prueba el archivo ``env.js`` debería ser parecido a este:
```jsx
const nodeUrl = "ws://localhost:3000"
const apiUrl = "http://localhost:1111"
```

En cambio si es para "producción" para generar una apk y tal tendría que ser así:
```jsx
const nodeUrl = "wss://node.nullpointer.cat"
const apiUrl = "https://api.nullpointer.cat"
```

# Problemas
El instalador para pc y android ocupa mucho espacio porque la carpeta node_modules ocupa mucho porque se copian los paquetes de capacitor/electron que ocupan mucho, habría que hacer que no se copien esos paquetes.

# Aplicación en PC (Capacitor)
Ejecutar: (solo la primera vez)
```bash
npm i electron-packager -g
npm install --save-dev electron
```

Para ejecutar la aplicación sin crear un ejecutable haz:
```bash
npm start
```

Para crear un ejecutable (para Windows):
```bash
electron-packager . "nombre-del-directorio" --platform=win32 --arch=x64
```

Si falla prueba a borrar la carpeta ``node_modules`` y luego ejecuta:
```bash
npm i
```

La configuración de Capacitor está en ``main.js``.

# Aplicación en móvil (Electron)

[Instala Android Studio](https://developer.android.com/studio) y crea un emulador de android.

Ejecutar: (solo la primera vez)
```bash
mkdir www
npm install @capacitor/core @capacitor/cli 
npx cap init
npm install @capacitor/android
npx cap add android
```

Ahora copia el proyecto entero (menos la carpeta android) en wwww y ejecuta:
```bash
npx cap copy android
```

Cada vez que quieras actualizar la aplicación, pega en www la web actualizada y ejecuta:
```bash
npx cap sync android
```

si no funciona haz:
```bash
npx cap copy android
```

Para correr el proyecto en Android Studio ejecuta:
```bash
npx cap open android
```

Dale al botón de ejecutar de la barra superior:
![img](https://imgur.com/vcd47rw.png)

Si al ejecutar dar un error de "Duplicate Resources" hay que borrar el archivo 
``android\app\src\main\assets\public\node_modules\mingo\dist\mingo.min.js.gz``

Al abrir el emulador busca la aplicación escape-game en la lista de aplicaciones.
![img](https://imgur.com/9piN9m3.png)

## Exportar APK
- Ir a **Build > Build Bundle(s) / APK (s) > Build APK(s)**
- Cuando termine, en la esquina inferior derecha, aparecerá un menú, dale a **locate** para ver dónde se ha guardado la APK.

## Icono aplicación y Splash
El icono de aplicación y splash se guardan en ``android\app\src\main\res``. 

Las imágenes ya están creadas pero no sé cómo hacer que las utilice sin pegarlas manualmente en esa carpeta, así que borra todo lo de esa carpeta y pega el contenido de [este zip](https://drive.google.com/file/d/1Vmu-ORLbKJtDggZg1Nr1mClK76rV-JCh/view?usp=sharing).
