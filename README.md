# Taller de Despliegue - Marketplace con Docker

Este repositorio contiene el código fuente para el despliegue de una plataforma Marketplace, usando React, Vite (Frontend), Express y MySQL (Backend). Toda la arquitectura se ha dockerizado cumpliendo estrictamente con los lineamientos del taller (sin herramientas de orquestación como docker-compose).

## Tecnologías Utilizadas
- **Frontend**: React, Vite, TypeScript, Nginx.
- **Backend**: Node.js, Express, TypeScript, TypeORM.
- **Base de Datos**: MySQL 8.
- **Despliegue**: Manual Docker Networking & Volumes, Multi-stage builds.

---

## Estructura del Proyecto
- `/front`: Código fuente y configuraciones de React, Vite y Nginx Proxy.
- `/back`: Código fuente y configuraciones de Node, Express y un archivo `init.sql` para poblar la DB inicial.
- `/README.md`: Este instructivo paso a paso.

---

## Instrucciones Paso a Paso de Despliegue

La solución requiere crear todos los elementos de Docker manualmente en un orden estricto. **Ejecuta estos comandos en tu terminal ubicándote en la raíz de este proyecto.**

### 1. Creación de Redes y Volúmenes
Se utilizarán dos redes Docker diferentes para aislar el tráfico (Front ↔ Back y Back ↔ DB), además de separar la persistencia de datos.

```bash
# 1.1 Crear las redes Docker
docker network create front-back-net
docker network create back-db-net

# 1.2 Crear el volumen para la persistencia de datos de MySQL
docker volume create db-data
```

### 2. Levantando la Base de Datos (MySQL)
Ejecutaremos el primer sub-contenedor, un MySQL que persistirá sus archivos en `db-data` y cargará el diseño y datos iniciales exportados usando el script que migramos a `back/init.sql`.

```bash
docker run -d \
  --name db \
  --network back-db-net \
  -v db-data:/var/lib/mysql \
  -v $(pwd)/back/init.sql:/docker-entrypoint-initdb.d/init.sql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=marketplace \
  mysql:8
```
*(Nota: En Windows por PowerShell reemplaza `$(pwd)` por `${PWD}`)*

### 3. Construcción y Despliegue del Backend
El Backend utiliza *multi-stage build* (Instala dependencias y compila el TS en la Etapa 1, y ejecuta una instancia limpia y ligera de Node en la Etapa 2).

```bash
# 3.1 Construir la imagen de Docker del backend
docker build -t app-back ./back

# 3.2 Ejecutar el contenedor del backend
docker run -d \
  --name backend \
  --network back-db-net \
  -e DB_HOST=db \
  -e DB_USER=root \
  -e DB_PASSWORD=root \
  -e DB_NAME=marketplace \
  -e PORT=3000 \
  app-back

# 3.3 El backend debe comunicarse con el frontend también, 
# por ende lo añadimos a la segunda red:
docker network connect front-back-net backend
```

### 4. Construcción y Despliegue del Frontend (Nginx Proxy)
El Frontend utiliza Nginx tanto para servir estáticos como para actuar de **proxy inverso** (`/api/` -> `http://backend:3000/`).

```bash
# 4.1 Construir la imagen del frontend
docker build -t app-front ./front

# 4.2 Ejecutar el frontend y mapearlo al puerto 80 del host
docker run -d \
  --name frontend \
  --network front-back-net \
  -p 80:80 \
  app-front
```

### 5. Finalización
Abre tu navegador e ingresa a `http://localhost`. El frontend ya debería de conectarse internamente con Nginx, y Nginx resolverá las peticiones que empiecen con `/api/` enviándolas al contenedor `backend`.
