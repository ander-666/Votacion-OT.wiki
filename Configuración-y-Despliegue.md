# Requisitos previos

## Frontend
- Instalar node.js, actualmente la versión 22.14
- Instalar extensión "React Developer Tools" en el navegador.
- Instalar extensiones en VS Code:
    - ES7+ React/Redux/React-Native snippets
    - EsLint
    - HTML CSS Support
    - npm Intellisense
    - Prettier - Code formatter
    - VSCode React Refactor


## Backend
- Instalar Visual Studio Code
- Instalar version Java 17 o superior
- Instalar Docker engine y docker compose
- Instalar git
- Instalar extensiones en Visual Studio Code:
    - Extension pack de spring/springboot
    - Extension pack de Java 
    - Extension de docker
    - Extension de docker compose
    - Extension de GitHub pull requests
    - Github Actions
    - Prettier code formater

## Clonar repositorio de GitHub en Visual Studio Core
Utilizamos el comando:

_git clone https://github.com/ander-666/Votacion-OT.git_

Navegar a tu repositorio con el comando:

_cd Votacion-OT_

## Levantar servicios
Ahora debemos levantar todos los contenedores necesarios (asegúrate de tener Docker y Docker Compose instalados).
En la raíz del proyecto, deberías encontrar un archivo docker-compose.yml. Este archivo define todos los servicios que se ejecutan como contenedores, como la base de datos, el backend...

Utilizamos el comando:

_docker-compose up --build_

Esto construirá y levantará los contenedores definidos en el archivo docker-compose.yml.
