# 🔄 Flujo del sistema (Despliegue en AWS)

El sistema se despliega automáticamente en AWS mediante Terraform y una pipeline CI/CD. A continuación se describe el nuevo flujo de funcionamiento.

## 1. Inicio de sesión - Autenticación con Keycloak

- El usuario accede al **frontend público** a través del balanceador de carga externo (ALB).
- El frontend redirige al usuario a **Keycloak** para autenticarse.
- Keycloak, desplegado como un servicio en ECS, valida las credenciales y devuelve un **JWT Token** y un **ID Token**.

## 2. Acceso al Frontend (React)

- El frontend está desplegado como un servicio en ECS y expuesto al público mediante el **Application Load Balancer externo**.
- Una vez autenticado, el frontend utiliza el JWT Token para realizar peticiones autenticadas.

## 3. Enrutamiento a través de Kong (API Gateway)

- Las peticiones que requieren backend se redirigen desde el frontend a **Kong**, que está desplegado como un servicio interno.
- Kong se comunica a través del **Application Load Balancer interno**, accesible solo dentro de la VPC.

## 4. Validación del JWT en Kong

- Kong valida que el JWT Token sea válido y emitido por Keycloak.
- Si es válido, reenvía la solicitud al backend correspondiente.
- También puede aplicar reglas adicionales como rate limiting, rutas, etc.

## 5. Acceso al Backend (Spring Boot)

- El backend (Spring Boot) se ejecuta como una **task en ECS**.
- Solo es accesible internamente a través del ALB interno y el Gateway Kong.
- Gestiona la lógica de votaciones: registrar votos, consultar resultados, validar usuarios, etc.

## 6. Interacción con la Base de Datos (PostgreSQL)

- El backend accede a una instancia de **PostgreSQL en AWS** (por ejemplo, RDS).
- Toda la persistencia se gestiona aquí: usuarios, votos, resultados, etc.

## 7. Devolución de la respuesta

- El backend responde a Kong.
- Kong reenvía la respuesta al frontend.
- El frontend muestra los datos al usuario autenticado.

---

## 🧱 Infraestructura desplegada con Terraform

La pipeline aplica automáticamente una infraestructura que incluye:

- ✅ **2 Application Load Balancers (ALB)**:
  - Uno **externo** para el frontend y acceso público
  - Uno **interno** para comunicación entre servicios (Kong, backend, Keycloak)
- ✅ **Cluster ECS (Fargate)** con servicios para:
  - Frontend
  - Backend
  - Kong + kong-migrations
  - Keycloak
- ✅ **Task Definitions** específicas para cada servicio
- ✅ **VPC personalizada** con subredes públicas y privadas
- ✅ **Grupos de seguridad** configurados para restringir el acceso entre servicios
