**En esta sección, se detalla la estructura del proyecto y el propósito de cada carpeta y archivo.**

# Backend
Esta sección contiene el código del backend de la plataforma de votación de OT. Está creado con Java Spring Boot y tiene el siguiente contenido.

## Carpetas y archivos del backend:
| 📂 Carpeta / Archivo       | 📄 Descripción                                      |
|---------------------------|--------------------------------------------------|
| **[backend/ot_backend](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend)**  | 📂 Carpeta raíz del backend |
| ├── **[src/main/java/com/ot/backend/ot_backend](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend)** | 📂 Código fuente principal |
| │   ├── **[config/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/config)** | 📦 Componentes reutilizables |
| │   │   ├── [`LocaleConfig.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/config/LocaleConfig.java) | 📌 Navbar principal de la aplicación |
| │   │   ├── [`WebConfig.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/config/WebConfig.java) | 📌 Pie de página común en todas las páginas |
| │   ├── **[controller/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/controller)** | 📄 Páginas principales de la aplicación |
| │   │   ├── [`AuthController.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/controller/AuthController.java) | 🏠 Página de inicio |
| │   │   ├── [`ParticipantController.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/controller/ParticipantController.java) | 🔐 Pantalla de inicio de sesión |
| │   │   ├── [`UserController.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/controller/UserController.java) | 📝 Pantalla de registro de usuarios |
| │   │   ├── [`VoteController.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/controller/VoteController.java) | 📊 Página con los resultados de votaciones |
| │   ├── **[domain/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/domain)** | ⚙️ Hooks personalizados |
| │   │   ├── [`Gala.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/domain/Gala.java) | 🔑 Manejo de autenticación con Keycloak |
| │   │   ├── [`Participant.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/domain/Participant.java) | 🔄 Hook reutilizable para llamadas a APIs |
| │   │   ├── [`User.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/domain/User.java) | 🔄 Hook reutilizable para llamadas a APIs |
| │   │   ├── [`VoteId.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/domain/VoteId.java) | 🔄 Hook reutilizable para llamadas a APIs |
| │   ├── **[dto/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/dto)** | 🔗 Gestión de llamadas a la API |
| │   │   ├── [`LoginDto.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/dto/LoginDto.java) | 🌍 Configuración de endpoints |
| │   │   ├── [`RegisterDto.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/dto/RegisterDto.java) | 🔑 Funciones para autenticación y usuarios |
| │   │   ├── [`ResultadoVotacionDto.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/dto/ResultadoVotacionDto.java) | 🗳️ Lógica de votaciones |
| │   ├── **[repository/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/repository)** | 🎨 Estilos globales y themes |
| │   │   ├── [`GalaRepository.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/repository/GalaRepository.java) | 🌈 Definición de colores y estilos generales |
| │   │   ├── [`ParticipantRepository.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/repository/ParticipantRepository.java) | ✨ Estilos aplicados a toda la app |
| │   │   ├── [`VoteRepository.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/repository/VoteRepository.java) | ✨ Estilos aplicados a toda la app |
| │   ├── **[security/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/security)** | 🔗 Gestión de llamadas a la API |
| │   │   ├── [`SpringSecurityConfig.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/security/SpringSecurityConfig.java) | 🌍 Configuración de endpoints |
| │   ├── **[service/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/service)** | 🔗 Gestión de llamadas a la API |
| │   │   ├── [`AuthServicelmpl.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/service/AuthServicelmpl.java) | 🌍 Configuración de endpoints |
| │   │   ├── [`ParticipantService.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/service/ParticipantService.java) | 🔑 Funciones para autenticación y usuarios |
| │   │   ├── [`VoteService.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/service/VoteService.java) | 🗳️ Lógica de votaciones |
| │   ├── **[utils/](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/utils)** | 🔗 Gestión de llamadas a la API |
| │   │   ├── [`JwtTokenProvider.java`](https://github.com/ander-666/Votacion-OT/blob/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/utils/JwtTokenProvider.java) | 🌍 Configuración de endpoints |
| ├── **[src/main/resources](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources)** | 📂 Archivos estáticos |
| │   │   ├── [**db/**](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db)  | 📂 Carpeta que contiene archivos relacionados con la base de datos. |
| │   │   │   ├── [**database_scripts/**](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db/database_scripts) | 📂 Scripts SQL utilizados para la inicialización de la base de datos. |
| │   │   │   │   ├── [`initialize_database.sql`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db/database_scripts/initialize_database.sql) | 📜 Script que crea las tablas y relaciones necesarias. |
| │   │   │   ├── [**migration/**](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db/migration)  | 📂 Migraciones para la evolución de la base de datos con Flyway. |
| │   │   │   │   ├── [`V1__Initial.sql`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db/migration/V1__Initial.sql) | 📜 Migración inicial que crea las estructuras básicas de datos. |
| │   │   │   │   ├── [`V2__Data_insertion.sql`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/db/migration/V2__Data_insertion.sql) | 📜 Migración que inserta datos iniciales en la base de datos. |
| │   │   ├── [`application-local.properties`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/application-local.properties) | ⚙️ Configuración para el entorno de desarrollo local. |
| │   │   ├── [`application-prod.properties`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/application-prod.properties) | ⚙️ Configuración para el entorno de producción. |
| │   │   ├── [`application-stg.properties`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/application-stg.properties) | ⚙️ Configuración para el entorno de staging. |
| │   │   ├── [`application.properties`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/resources/application.properties) | ⚙️ Configuración general y común de la aplicación. |
| ├── [`OtBackendApplication.java`](https://github.com/ander-666/Votacion-OT/tree/dev/Backend/ot_backend/src/main/java/com/ot/backend/ot_backend/OtBackendApplication.java) | 🚀 Clase principal que inicia la aplicación Spring Boot. |



## config/

### Configuración de la aplicación y componentes reutilizables.

| Componente          | Descripción                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------ |
| `LocaleConfig.java` | 🌐 Configura la localización y manejo de idiomas.                                          |
| `WebConfig.java`    | 🔧 Configuración general de la aplicación, incluyendo CORS y manejo de recursos estáticos. |

## controller/

### Controladores que manejan solicitudes HTTP y retornan respuestas.

| Componente                   | Descripción                                            |
| ---------------------------- | ------------------------------------------------------ |
| `AuthController.java`        | 🔐 Maneja la autenticación y autorización de usuarios. |
| `ParticipantController.java` | 👥 Controla la gestión de participantes.               |
| `UserController.java`        | 👤 Gestiona la administración de usuarios.             |
| `VoteController.java`        | 📊 Controla las votaciones y su procesamiento.         |

## domain/

### Define las entidades y modelos de la aplicación.

| Componente         | Descripción                                                          |
| ------------------ | -------------------------------------------------------------------- |
| `Gala.java`        | 🎉 Representa la entidad Gala en la base de datos.                   |
| `Participant.java` | 👥 Define la entidad de Participante.                                |
| `User.java`        | 👤 Define la entidad de Usuario.                                     |
| `VoteId.java`      | 🆔 Clase auxiliar para la clave compuesta en la entidad de Votación. |

## dto/

### Define los objetos de transferencia de datos (DTO).

| Componente                  | Descripción                                          |
| --------------------------- | ---------------------------------------------------- |
| `LoginDto.java`             | 📧 DTO para manejar solicitudes de inicio de sesión. |
| `RegisterDto.java`          | 📝 DTO para registrar nuevos usuarios.               |
| `ResultadoVotacionDto.java` | 📊 DTO para devolver resultados de votaciones.       |

## repository/

### Interfaces para la interacción con la base de datos mediante JPA/Hibernate.

| Componente                   | Descripción                                              |
| ---------------------------- | -------------------------------------------------------- |
| `GalaRepository.java`        | 🎉 Acceso a la entidad Gala en la base de datos.         |
| `ParticipantRepository.java` | 👥 Acceso a la entidad Participante en la base de datos. |
| `VoteRepository.java`        | 🗳️ Acceso a la entidad Votación en la base de datos.    |

## security/

### Configuración de seguridad de la aplicación.

| Componente                  | Descripción                                             |
| --------------------------- | ------------------------------------------------------- |
| `SpringSecurityConfig.java` | 🔑 Configuración de seguridad mediante Spring Security. |

## service/

### Servicios que contienen la lógica de negocio de la aplicación.

| Componente                | Descripción                                        |
| ------------------------- | -------------------------------------------------- |
| `AuthServicelmpl.java`    | 🔐 Implementación de autenticación y autorización. |
| `ParticipantService.java` | 👥 Servicio para la gestión de participantes.      |
| `VoteService.java`        | 📊 Servicio que gestiona la lógica de votaciones.  |

## utils/

### Utilidades y herramientas auxiliares.

| Componente              | Descripción                               |
| ----------------------- | ----------------------------------------- |
| `JwtTokenProvider.java` | 🔑 Generación y validación de tokens JWT. |

### resources/db/:

Carpeta que contiene los scripts SQL necesarios para la inicialización de la base de datos.
Se pueden incluir scripts para crear tablas, insertar datos iniciales, realizar migraciones, etc.


# Frontend
Esta sección contiene el código del frontend de la plataforma de votación de OT. Está desarrollado con React, utiliza Vite para el bundling y Styled Components para los estilos. Se comunica con el backend a través de Kong API Gateway y gestiona la autenticación con Keycloak.

## Estructura del Proyecto

| 📂 Carpeta / Archivo       | 📄 Descripción                                      |
|---------------------------|--------------------------------------------------|
| **[frontend/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones)**             | 📂 Carpeta raíz del frontend                      |
| ├── **[src/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src)**              | 📂 Código fuente principal                        |
| │   ├── **[assets/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src/assets)**   | 📂 Archivos estáticos y recursos                  |
| │   │   ├── [`react.svg`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/assets/react.svg) | 🖼️ Imagen SVG de React |
| │   ├── **[components/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src/components)**   | 📦 Componentes reutilizables                      |
| │   │   ├── [`BackgroundParticles.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/BackgroundParticles.jsx)  | 🎨 Fondo con partículas animadas |
| │   │   ├── [`Button.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Button.jsx)  | 🔘 Botón genérico reutilizable |
| │   │   ├── [`CTAButton.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/CTAButton.jsx) | 💡 Botón de llamada a la acción |
| │   │   ├── [`EventCalendar.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/EventCalendar.jsx) | 📅 Componente para el calendario de eventos |
| │   │   ├── [`Forum.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Forum.jsx) | 📢 Componente para el foro de discusión |
| │   │   ├── [`HeroSection.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/HeroSection.jsx) | 🌟 Sección hero de la página principal |
| │   │   ├── [`LoginPopup.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/LoginPopup.jsx) | 📌 Modal para autenticación de usuarios |
| │   │   ├── [`OTPlaylist.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/OTPlaylist.jsx) | 🎶 Componente de la lista de reproducción |
| │   │   ├── [`Participant.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Participant.jsx) | 👤 Componente para mostrar un participante |
| │   │   ├── [`ParticipantCard.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantCard.jsx) | 🧾 Tarjeta con información del participante |
| │   │   ├── [`ParticipantCarousel.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantCarousel.jsx) | 🎡 Carrusel de participantes |
| │   │   ├── [`ParticipantModal.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantModal.jsx) | 📝 Modal para detalles del participante |
| │   │   ├── [`ParticipantsGrid.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantsGrid.jsx) | 🗂️ Grid de participantes |
| │   │   ├── [`RankingList.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/RankingList.jsx) | 🏆 Lista de ranking de participantes |
| │   │   ├── [`Sidebar.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Sidebar.jsx) | 🗂️ Barra lateral de navegación |
| │   │   ├── [`TeamCard.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/TeamCard.jsx) | 👥 Tarjeta para mostrar un equipo |
| │   │   ├── [`TeamSection.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/TeamSection.jsx) | 🧑‍🤝‍🧑 Sección para mostrar equipo |
| │   │   ├── [`VoteBackButton.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteBackButton.jsx) | 🔙 Botón para regresar a la votación |
| │   │   ├── [`VoteResultsChart.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteResultsChart.jsx) | 📊 Gráfico de resultados de votación |
| │   │   ├── [`VoteSummary.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteSummary.jsx) | 📝 Resumen de votaciones |
| │   ├── **[context/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src/context)**    | 🔄 Gestión de estado global de la aplicación |
| │   │   ├── [`ParticipantProvider.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/context/ParticipantProvider.jsx) | 🧑‍🤝‍🧑 Proveedor de participantes |
| │   │   ├── [`SessionProvider.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/context/SessionProvider.jsx) | 🖥️ Proveedor de sesión de usuario |
| │   │   ├── [`participantContext.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/context/participantContext.js) | 🧑‍🤝‍🧑 Contexto de participantes |
| │   │   ├── [`sessionContext.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/context/sessionContext.js) | 🔒 Contexto de sesión |
| │   ├── **[hooks/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src/hooks)**        | ⚙️ Hooks personalizados                           |
| │   │   ├── [`useParticipant.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/hooks/useParticipant.js)  | 🧑‍🤝‍🧑 Hook para gestionar participantes |
| │   │   ├── [`useSession.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/hooks/useSession.js) | 🔐 Hook para gestionar sesión de usuario |
| │   ├── **[pages/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/src/pages)**        | 📄 Páginas principales de la aplicación           |
| │   │   ├── [`Calendario.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Calendario.jsx)    | 📅 Página del calendario de eventos |
| │   │   ├── [`Foro.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Foro.jsx) | 🗣️ Página de foro |
| │   │   ├── [`Home.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Home.jsx)    | 🏠 Página de inicio                              |
| │   │   ├── [`Inicio.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Inicio.jsx) | 🏠 Página principal de la aplicación |
| │   │   ├── [`Login.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Login.jsx)   | 🔐 Pantalla de inicio de sesión                   |
| │   │   ├── [`Playlist.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Playlist.jsx) | 🎶 Página con la lista de reproducción |
| │   │   ├── [`Ranking.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Ranking.jsx) | 🏆 Página de ranking de participantes |
| │   │   ├── [`Register.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Register.jsx) | 📝 Pantalla de registro de usuarios            |
| │   │   ├── [`Resultados.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Resultados.jsx) | 📊 Página con los resultados de votaciones |
| │   │   ├── [`SobreNosotros.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/SobreNosotros.jsx) | ℹ️ Página de información sobre nosotros | | │ ├── [App.jsx](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/App.jsx) | 🏠 Definición de rutas y estructura principal | | │ ├── [config.json](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/config.json) | ⚙️ Configuración de la aplicación | | │ ├── [fetchData.js](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/fetchData.js) | 🔄 Lógica para hacer fetch de datos | | │ ├── [index.css](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/index.css) | ✨ Estilos globales | | │ ├── [main.jsx](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/main.jsx) | 🚀 Punto de entrada de la aplicación | | ├── [public/](https://github.com/ander-666/Votacion-OT/tree/dev/Frontend/ot-votaciones/public) | 📂 Archivos estáticos | | │ ├── [index.html](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/public/index.html) | 📄 Página base HTML de React | | │ ├── [logo.png](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/public/logo.png) | 🖼️ Logo de la aplicación | | ├── [package.json](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/package.json) | 📦 Dependencias y scripts | | ├── [vite.config.js](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/vite.config.js) | ⚙️ Configuración de Vite |



## components/
### Contiene componentes reutilizables, lo que permite que el código sea más modular y fácil de mantener.

| Componente               | Descripción                                         |
|--------------------------|-----------------------------------------------------|
| [`BackgroundParticles.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/BackgroundParticles.jsx) | 🎨 Fondo con partículas animadas |
| [`Button.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Button.jsx) | 🔘 Botón genérico reutilizable |
| [`CTAButton.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/CTAButton.jsx) | 💡 Botón de llamada a la acción |
| [`EventCalendar.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/EventCalendar.jsx) | 📅 Componente para el calendario de eventos |
| [`Forum.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Forum.jsx) | 📢 Componente para el foro de discusión |
| [`HeroSection.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/HeroSection.jsx) | 🌟 Sección hero de la página principal |
| [`LoginPopup.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/LoginPopup.jsx) | 📌 Modal para autenticación de usuarios |
| [`OTPlaylist.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/OTPlaylist.jsx) | 🎶 Componente de la lista de reproducción |
| [`Participant.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Participant.jsx) | 👤 Componente para mostrar un participante |
| [`ParticipantCard.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantCard.jsx) | 🧾 Tarjeta con información del participante |
| [`ParticipantCarousel.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantCarousel.jsx) | 🎡 Carrusel de participantes |
| [`ParticipantModal.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantModal.jsx) | 📝 Modal para detalles del participante |
| [`ParticipantsGrid.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/ParticipantsGrid.jsx) | 🗂️ Grid de participantes |
| [`RankingList.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/RankingList.jsx) | 🏆 Lista de ranking de participantes |
| [`Sidebar.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/Sidebar.jsx) | 🗂️ Barra lateral de navegación |
| [`TeamCard.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/TeamCard.jsx) | 👥 Tarjeta para mostrar un equipo |
| [`TeamSection.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/TeamSection.jsx) | 🧑‍🤝‍🧑 Sección para mostrar equipo |
| [`VoteBackButton.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteBackButton.jsx) | 🔙 Botón para regresar a la votación |
| [`VoteResultsChart.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteResultsChart.jsx) | 📊 Gráfico de resultados de votación |
| [`VoteSummary.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/components/VoteSummary.jsx) | 📝 Resumen de votaciones |

## pages/
### Contiene las páginas principales de la aplicación. Cada una de ellas representa una vista dentro de la app.

| Componente               | Descripción                                         |
|--------------------------|-----------------------------------------------------|
| [`Calendario.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Calendario.jsx) | 📅 Página del calendario de eventos |
| [`Foro.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Foro.jsx) | 🗣️ Página de foro |
| [`Home.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Home.jsx) | 🏠 Página de inicio                              |
| [`Inicio.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Inicio.jsx) | 🏠 Página principal de la aplicación |
| [`Login.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Login.jsx) | 🔐 Pantalla de inicio de sesión                   |
| [`Playlist.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Playlist.jsx) | 🎶 Página con la lista de reproducción |
| [`Ranking.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Ranking.jsx) | 🏆 Página de ranking de participantes |
| [`Register.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Register.jsx) | 📝 Pantalla de registro de usuarios            |
| [`Resultados.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/Resultados.jsx) | 📊 Página con los resultados de votaciones |
| [`SobreNosotros.jsx`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/pages/SobreNosotros.jsx) | ℹ️ Página de información sobre nosotros |

## hooks/
### Contiene hooks personalizados para encapsular lógica reutilizable.

| Componente               | Descripción                                         |
|--------------------------|-----------------------------------------------------|
| [`useParticipant.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/hooks/useParticipant.js) | 🧑‍🤝‍🧑 Hook para gestionar participantes |
| [`useSession.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/hooks/useSession.js) | 🔐 Hook para gestionar sesión de usuario |

## services/
### Contiene la lógica de interacción con la API para mantener un código más limpio.

| Componente               | Descripción                                         |
|--------------------------|-----------------------------------------------------|
| [`api.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/services/api.js) | 🌍 Configuración de endpoints |
| [`authService.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/services/authService.js) | 🔑 Funciones para autenticación (login, logout, obtener usuario) |
| [`voteService.js`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/services/voteService.js) | 🗳️ Funciones para enviar y obtener votaciones |

## styles/
### Contiene estilos globales de la aplicación.

| Componente               | Descripción                                         |
|--------------------------|-----------------------------------------------------|
| [`variables.css`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/styles/variables.css) | 🌈 Definición de colores y estilos generales |
| [`global.css`](https://github.com/ander-666/Votacion-OT/blob/dev/Frontend/ot-votaciones/src/styles/global.css) | ✨ Estilos aplicados a toda la app |

