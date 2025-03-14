# Backend
En esta sección, se detalla la estructura del proyecto y el propósito de cada carpeta y archivo.

## Carpetas y Archivos del Backend:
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