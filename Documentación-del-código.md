# Backend
En esta sección, se detalla la estructura del proyecto y el propósito de cada carpeta y archivo.

## Carpetas y archivos del backend:
| 📂 Carpeta / Archivo       | 📄 Descripción                                      |
|---------------------------|--------------------------------------------------|
| **backend/**             | 📂 Carpeta raíz del backend                        |
| ├── **src/**              | 📂 Código fuente principal                        |
| │   ├── **config/**   | 📦 Componentes reutilizables                      |
| │   │   ├── `Header.jsx`  | 📌 Navbar principal de la aplicación              |
| │   │   ├── `Footer.jsx`  | 📌 Pie de página común en todas las páginas       |
| │   │   ├── `ParticipantCard.jsx` | 📌 Tarjeta para mostrar participantes |
| │   │   ├── `LoginPopup.jsx` | 📌 Modal para autenticación de usuarios      |
| │   ├── **controller/**        | 📄 Páginas principales de la aplicación           |
| │   │   ├── `Home.jsx`    | 🏠 Página de inicio                              |
| │   │   ├── `Login.jsx`   | 🔐 Pantalla de inicio de sesión                   |
| │   │   ├── `Register.jsx` | 📝 Pantalla de registro de usuarios            |
| │   │   ├── `Resultados.jsx` | 📊 Página con los resultados de votaciones |
| │   ├── **domain/**        | ⚙️ Hooks personalizados                           |
| │   │   ├── `useAuth.js`  | 🔑 Manejo de autenticación con Keycloak          |
| │   │   ├── `useFetch.js` | 🔄 Hook reutilizable para llamadas a APIs        |
| │   ├── **dto/**     | 🔗 Gestión de llamadas a la API                  |
| │   │   ├── `api.js`      | 🌍 Configuración de endpoints                    |
| │   │   ├── `authService.js` | 🔑 Funciones para autenticación y usuarios  |
| │   │   ├── `voteService.js` | 🗳️ Lógica de votaciones                     |
| │   ├── **repository/**       | 🎨 Estilos globales y themes                      |
| │   │   ├── `variables.css` | 🌈 Definición de colores y estilos generales |
| │   │   ├── `global.css`  | ✨ Estilos aplicados a toda la app               |
| │   ├── **security/**     | 🔗 Gestión de llamadas a la API                  |
| │   │   ├── `api.js`      | 🌍 Configuración de endpoints                    |
| │   │   ├── `authService.js` | 🔑 Funciones para autenticación y usuarios  |
| │   │   ├── `voteService.js` | 🗳️ Lógica de votaciones                     |
| │   ├── **service/**     | 🔗 Gestión de llamadas a la API                  |
| │   │   ├── `api.js`      | 🌍 Configuración de endpoints                    |
| │   │   ├── `authService.js` | 🔑 Funciones para autenticación y usuarios  |
| │   │   ├── `voteService.js` | 🗳️ Lógica de votaciones                     |
| │   ├── **utils/**     | 🔗 Gestión de llamadas a la API                  |
| │   │   ├── `api.js`      | 🌍 Configuración de endpoints                    |
| │   │   ├── `authService.js` | 🔑 Funciones para autenticación y usuarios  |
| │   │   ├── `voteService.js` | 🗳️ Lógica de votaciones                     |
| ├── **public/**           | 📂 Archivos estáticos                             |
| │   ├── `index.html`      | 📄 Página base HTML de React                      |
| │   ├── `logo.png`        | 🖼️ Logo de la aplicación                        |
| ├── `OtBackendApplication.java`        | 📦 Dependencias y scripts                         |

### controller/:

Los controladores son responsables de manejar las solicitudes HTTP entrantes y retornar las respuestas adecuadas.
Cada controlador es una capa que recibe peticiones REST y delega la lógica de negocio a los servicios.

### domain/:

Contiene las clases de dominio que representan las entidades del sistema, las cuales mapean las tablas en la base de datos. Cada entidad puede tener una clave primaria compuesta, y está relacionada con otras entidades mediante anotaciones JPA.

### dto/ (Data Transfer Object):

Contiene los objetos de transferencia de datos. Estos objetos se utilizan para pasar los datos entre las capas del sistema, especialmente entre el backend y el frontend, para evitar exponer la estructura interna de las entidades.

### repository/:

La capa de repositorio contiene interfaces que extienden JpaRepository y definen los métodos para interactuar con la base de datos. Son responsables de realizar las operaciones CRUD y otras consultas personalizadas.

### security/:

Esta carpeta maneja toda la configuración relacionada con la seguridad de la aplicación.

### service/:

La capa de servicio contiene la lógica de negocio de la aplicación. Los servicios se encargan de procesar los datos y coordinar las interacciones entre los controladores y los repositorios.

### config/:

Esta carpeta contiene configuraciones adicionales para la aplicación web.

### utils/:

Contiene la clase que proporciona los métodos necesarios para generar, validar y extraer información de los JWT utilizados para la autenticación en el sistema

### resources/db/:

Carpeta que contiene los scripts SQL necesarios para la inicialización de la base de datos.
Se pueden incluir scripts para crear tablas, insertar datos iniciales, realizar migraciones, etc.


# Frontend
Este repositorio contiene el código del frontend de la plataforma de votación de OT. Está desarrollado con React, utiliza Vite para el bundling y Styled Components para los estilos. Se comunica con el backend a través de Kong API Gateway y gestiona la autenticación con Keycloak.

## Estructura del Proyecto

| 📂 Carpeta / Archivo       | 📄 Descripción                                      |
|---------------------------|--------------------------------------------------|
| **frontend/**             | 📂 Carpeta raíz del frontend                      |
| ├── **src/**              | 📂 Código fuente principal                        |
| │   ├── **components/**   | 📦 Componentes reutilizables                      |
| │   │   ├── `Header.jsx`  | 📌 Navbar principal de la aplicación              |
| │   │   ├── `Footer.jsx`  | 📌 Pie de página común en todas las páginas       |
| │   │   ├── `ParticipantCard.jsx` | 📌 Tarjeta para mostrar participantes |
| │   │   ├── `LoginPopup.jsx` | 📌 Modal para autenticación de usuarios      |
| │   ├── **pages/**        | 📄 Páginas principales de la aplicación           |
| │   │   ├── `Home.jsx`    | 🏠 Página de inicio                              |
| │   │   ├── `Login.jsx`   | 🔐 Pantalla de inicio de sesión                   |
| │   │   ├── `Register.jsx` | 📝 Pantalla de registro de usuarios            |
| │   │   ├── `Resultados.jsx` | 📊 Página con los resultados de votaciones |
| │   ├── **hooks/**        | ⚙️ Hooks personalizados                           |
| │   │   ├── `useAuth.js`  | 🔑 Manejo de autenticación con Keycloak          |
| │   │   ├── `useFetch.js` | 🔄 Hook reutilizable para llamadas a APIs        |
| │   ├── **services/**     | 🔗 Gestión de llamadas a la API                  |
| │   │   ├── `api.js`      | 🌍 Configuración de endpoints                    |
| │   │   ├── `authService.js` | 🔑 Funciones para autenticación y usuarios  |
| │   │   ├── `voteService.js` | 🗳️ Lógica de votaciones                     |
| │   ├── **styles/**       | 🎨 Estilos globales y themes                      |
| │   │   ├── `variables.css` | 🌈 Definición de colores y estilos generales |
| │   │   ├── `global.css`  | ✨ Estilos aplicados a toda la app               |
| │   ├── `App.jsx`         | 🏠 Definición de rutas y estructura principal     |
| │   ├── `main.jsx`        | 🚀 Punto de entrada de la aplicación              |
| ├── **public/**           | 📂 Archivos estáticos                             |
| │   ├── `index.html`      | 📄 Página base HTML de React                      |
| │   ├── `logo.png`        | 🖼️ Logo de la aplicación                        |
| ├── `package.json`        | 📦 Dependencias y scripts                         |
| ├── `vite.config.js`      | ⚙️ Configuración de Vite                         |


## components/
###Contiene componentes reutilizables, lo que permite que el código sea más modular y fácil de mantener.

| Componente           | Descripción                                       |
|----------------------|-------------------------------------------------|
| `Header.jsx`        | Navbar con navegación entre páginas.            |
| `Footer.jsx`        | Pie de página con información relevante.         |
| `ParticipantCard.jsx` | Tarjeta de cada participante con su foto y datos. |
| `LoginPopup.jsx`    | Modal emergente para iniciar sesión con Keycloak. |



## pages/
### Contiene las páginas principales de la aplicación. Cada una de ellas representa una vista dentro de la app.

| Componente           | Descripción                                       |
|----------------------|-------------------------------------------------|
| `Home.jsx`        | Página principal con resumen de información.          |
| `Login.jsx`        | Página de autenticación para los usuarios.         |
| `Register.jsx` | Pantalla de registro para nuevos usuarios. |
| `Resultados.jsx`    | Página con los resultados de las votaciones. |

## hooks/
### Contiene hooks personalizados para encapsular lógica reutilizable.

| Componente           | Descripción                                       |
|----------------------|-------------------------------------------------|
| `useAuth.js`        | Manejo de autenticación con Keycloak.          |
| `useFetch.js`        | Hook reutilizable para hacer peticiones a la API.         |

## services/
### Contiene la lógica de interacción con la API para mantener un código más limpio.

| Componente           | Descripción                                       |
|----------------------|-------------------------------------------------|
| `api.js`        | Configuración base de los endpoints de la API.          |
| `authService.js`        | Funciones para autenticación (login, logout, obtener usuario).         |
| `voteService.js` | Funciones para enviar y obtener votaciones. |

## styles/
### Contiene estilos globales de la aplicación.

| Componente           | Descripción                                       |
|----------------------|-------------------------------------------------|
| `variables.css`        | Definición de colores y estilos globales.          |
| `global.css`        | Estilos aplicados a toda la app.         |