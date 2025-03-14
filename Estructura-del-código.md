Backend:
Java con Spring Boot para exponer las API.
Gestión de base de datos con Spring Data JPA (PostgreSQL).
Gestión de la seguridad con JWT para la autenticación y autorización.

Frontend:
Desarrollado en React, que consume las API expuestas por el backend para mostrar los resultados de votación y permitir la interacción de los usuarios.

API Gateway:
Kong está configurado para manejar las solicitudes de los usuarios y enrutar las peticiones hacia los servicios adecuados (backend, autenticación).

Base de Datos:
PostgreSQL para almacenar los datos de la votación, los participantes y la información del usuario.

Autenticación y Autorización:
Keycloak se usa para manejar la autenticación de usuarios, roles y permisos.