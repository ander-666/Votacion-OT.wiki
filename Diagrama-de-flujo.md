![](https://github.com/ander-666/Votacion-OT/blob/Modificacion_ADR-s/Untitled_Diagram.drawio.png)

# Flujo
## Inicio de Sesión - Autenticación en Keycloak
El Frontend (React) se comunica con Keycloak a través de la URL:

_http://keycloak:8180/?user=&passwd=_

Keycloak se encarga de validar las credenciales del usuario y devolver un JWT Token y un ID Token para identificar al usuario en futuras solicitudes.

## Acceso al Frontend (React)
El usuario accede a la interfaz frontend en la URL:
_http://localhost:8002/_

Este frontend utiliza el JWT Token proporcionado por Keycloak para interactuar con otros servicios.

## Comunicación con Kong API Gateway
Las solicitudes del frontend que requieren interacción con el backend se envían a Kong API Gateway mediante la URL:

_http://kong:8000/api/_

El Kong Gateway valida el JWT Token antes de permitir el acceso a los servicios internos.

## Validación del Token JWT (Kong API Gateway)
Kong se asegura de que el token JWT sea válido y emitido por el proveedor de identidades (Keycloak). Si el token no es válido, la solicitud es rechazada.
Kong también maneja consultas relacionadas con su propia base de datos para la gestión de API Keys u otras configuraciones necesarias.

## Acceso al Backend de Votación (Spring Boot)
Las solicitudes que pasan la validación de Kong son redirigidas al backend Java Spring Boot para el sistema de votación a través de la URL:

_http://votacion-backend:8080/_

El backend se encarga de manejar la lógica del sistema de votación, como guardar votos, validar si un usuario ya votó u obtener resultados de las votaciones.

## Interacción con la Base de Datos (Postgres SQL)
El backend se conecta a la base de datos Postgres SQL para almacenar y recuperar datos relacionados con participantes del concurso, votos emitidos por usuarios o consultas con resultados de la votación.

## Devolución de la Respuesta al Frontend
El backend responde con datos procesados que son devueltos al frontend a través de Kong API Gateway y finalmente se muestra la información al usuario.

