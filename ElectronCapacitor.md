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
electron-packager . <directorio> --platform=win32 --arch=x64
```

Si falla prueba a borrar la carpeta ``node_modules`` y luego ejecuta:
```bash
npm i
```

# Aplicación en móvil (Electron)

