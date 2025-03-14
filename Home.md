Welcome to the Votacion-OT wiki!

Este proyecto es una plataforma que permite realizar votaciones en línea a través de microservicios. Los usuarios pueden votar por sus concursantes favoritos, y los resultados de la votación se procesan en tiempo real. El sistema está compuesto por varios microservicios que incluyen la API principal, la gestión de autenticación y autorización (Keycloak), el frontend (React), un API Gateway (Kong) y una base de datos (PostgreSQL). La autenticación se maneja mediante API Key y JWT.

Las tecnologías utilizadas son:
Backend: Java + Spring Boot
Frontend: React 
Base de Datos: PostgreSQL
Autenticación y autorización: API Key, JWT, Keycloak (para gestionar usuarios y roles)
Despliegue: Docker Compose (para gestionar múltiples contenedores)
API Gateway: Kong (configurado para enrutar las solicitudes hacia los microservicios correspondientes)
