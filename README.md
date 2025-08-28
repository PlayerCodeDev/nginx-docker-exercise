# Nginx en Docker — Ejercicio Básico

Pequeño proyecto para levantar un servidor web **Nginx** dentro de un **contenedor Docker** y levantar una página estática. Ideal para practicar conceptos base: build de imagen, mapeo de puertos y ciclo de vida de contenedores.

## Requisitos
> [!IMPORTANT]
> **Docker** instalado y corriendo. Guía oficial: https://docs.docker.com/get-started/get-docker/

## Ejecución rápida

```bash
# 1) Clonar
git clone https://github.com/PlayerCodeDev/nginx-docker-exercise.git nginx-docker-exercise && cd nginx-docker-exercise

# 2) Construir la imagen (usa el Dockerfile de la raíz)
docker build -t web-nginx:latest .

# 3) Ejecutar el contenedor en segundo plano
docker run -d --name web -p 8080:80 web-nginx:latest

# 4) Probar en el navegador
# 👉 http://localhost:8080
```

<details> <summary>¿Qué hace cada flag?</summary>

- -d: ejecuta en segundo plano (detached).

- --name web: asigna nombre al contenedor.

- -p 8080:80: expone el puerto 8080 local al 80 del contenedor.

**Nota:** --rm elimina el contenedor al salir; útil si no usas -d.

</details>

## Comandos útiles

```bash
# Ver contenedores corriendo
docker ps

# Logs en tiempo real
docker logs -f web

# Detener y eliminar el contenedor
docker stop web && docker rm web

# Eliminar la imagen (opcional)
docker rmi web-nginx:latest
```

## Referencias
- Docker Docs - [https://docs.docker.com/](https://docs.docker.com/)
- Imagen oficial de Nginx - [https://hub.docker.com/_/nginx](https://hub.docker.com/_/nginx)
- Curso de Docker: Fundamentos (Platzi) - [https://platzi.com/cursos/docker-fundamentos/](https://platzi.com/cursos/docker-fundamentos/)