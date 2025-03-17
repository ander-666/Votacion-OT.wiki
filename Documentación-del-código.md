# Backend
En esta sección, se detalla la estructura del proyecto y el propósito de cada carpeta y archivo.

## Carpetas y archivos del backend:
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

## 📂 Estructura del Proyecto - Frontend

```plaintext
frontend/
│── src/
│   ├── components/  # Componentes reutilizables
│   ├── pages/       # Páginas principales
│   ├── hooks/       # Hooks personalizados
│   ├── services/    # API Calls y lógica de negocio
│   ├── styles/      # Estilos globales y themes
│   ├── App.jsx      # Definición de rutas
│   ├── main.jsx     # Punto de entrada
│── public/          # Archivos estáticos
│── package.json     # Dependencias y scripts
│── vite.config.js   # Configuración de Vite
´´´

## Principales Archivos y Componentes
Principales Archivos y Componentes

### main.jsx
Este es el punto de entrada de la aplicación donde se renderiza el componente raíz.

### App.jsx
Define las rutas principales de la aplicación utilizando React Router.

### api.js
Maneja las peticiones a la API. Aquí se incluyen ejemplos de llamadas con autenticación.

### ParticipantCard.jsx
Componente que representa la tarjeta de cada participante en la votación.

### useAuth.js
Hook personalizado para manejar la autenticación del usuario.


