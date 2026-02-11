

# 🐳 Teslo Shop Backend – Dockerized NestJS + PostgreSQL

Backend del proyecto Teslo Shop desarrollado con NestJS, completamente dockerizado utilizando:

Dockerfile multi-stage

Docker Compose (dev y prod)

PostgreSQL

Variables de entorno

Docker Hub

Este proyecto simula un entorno real profesional, separando:

✅ Desarrollo local
✅ Producción optimizada
✅ Publicación de imágenes
✅ Persistencia de base de datos

📁 Estructura del proyecto

```bash
Teslo-shop
├── src/
├── dist/
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env
├── .env.template
├── .dockerignore
├── package.json
```
## 🐳 Dockerfile (Multi-Stage)

Se utilizan múltiples etapas para optimizar la imagen:

Etapas

- dev → entorno desarrollo
- dev-deps → dependencias completas
- builder → build de NestJS
- prod-deps → solo dependencias productivas
- prod → imagen final liviana

Beneficios

- menor tamaño de imagen
- builds más rápidos
- mayor seguridad
- separación dev/prod

## ▶️ Ejecutar en local (desarrollo)

Modo desarrollo con:

bind volumes

hot reload

build local

`docker compose up --build`


Acceso:

`http://localhost:3000/api`

# 🚀 Ejecutar en producción

El archivo docker-compose.prod.yml NO construye la imagen localmente.
Docker descargará automáticamente la imagen desde Docker Hub.

`docker compose -f docker-compose.prod.yml up -d`


Esto usa:

image: <usuario-dockerhub>/<repo>:<tag>

# ☁️ Publicar tu propia imagen (Docker Hub)
Login
`docker login`

Build + Push multi-arquitectura
```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t <usuario-dockerhub>/<repo>:<tag> \
  --push .
```
Ejemplo real
`docker buildx build -t jhonajm/teslo-shop-backend:1.0.1 --push .`

# 📥 Descargar imagen

Cualquier persona puede usar tu imagen:

`docker pull <usuario-dockerhub>/<repo>:<tag>`

Ejemplo:

`docker pull jhonajm/teslo-shop-backend:1.0.1`
