# Requisitos previos

## Frontend
- Instalar Node.js, actualmente la versión 22.14
- Instalar extensión "React Developer Tools" en el navegador
- Instalar extensiones en VS Code:
  - ES7+ React/Redux/React-Native snippets
  - ESLint
  - HTML CSS Support
  - npm Intellisense
  - Prettier - Code formatter
  - VSCode React Refactor

## Backend
- Instalar Visual Studio Code
- Instalar Java 17 o superior
- Instalar Docker Engine y Docker Compose
- Instalar Git
- Instalar extensiones en Visual Studio Code:
  - Extension Pack de Spring/Spring Boot
  - Extension Pack de Java
  - Extension de Docker
  - Extension de Docker Compose
  - Extension de GitHub Pull Requests
  - GitHub Actions
  - Prettier - Code Formatter

## Infraestructura y despliegue

El despliegue en producción se gestiona con Terraform y AWS, y se ejecuta automáticamente mediante una pipeline CI/CD.

### Requisitos
- Tener configurado el AWS CLI (solo si se va a desplegar manualmente)
- Instalar [Terraform](https://developer.hashicorp.com/terraform/downloads)
- Tener acceso al repositorio con permisos de push a la rama `main` (para activar la pipeline)

### Flujo de despliegue
- Todo commit en la rama `main` activa una pipeline que:
  1. Aplica los archivos Terraform para desplegar en AWS.
  2. Construye y publica las imágenes Docker.
  3. Despliega los servicios en la nube.
- El despliegue es **automático**, por lo que no se requiere ejecutar comandos manualmente para subir a producción.
