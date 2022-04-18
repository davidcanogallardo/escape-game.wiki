# Login
todo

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

# Gestión de micrófonos

# 