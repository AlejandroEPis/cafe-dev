Cafe 01

Descripción

Cafe 01 es una página web estática de una cafetería ficticia.

La página tiene una estética simple relacionada con café y tecnología. Se usaron colores oscuros, tonos marrones y verdes para darle un estilo parecido a Matrix.

El proyecto fue realizado para el trabajo práctico de Ingeniería de Software, usando Git, GitHub y Docker.

Tecnologías utilizadas

- HTML
- CSS
- Docker
- Nginx
- Git
- GitHub

Requisitos previos

Para ejecutar el proyecto se necesita tener instalado:

- Git
- Docker Desktop
- Un navegador web

Instalación

Clonar el repositorio:

git clone https://github.com/AlejandroEPis/cafe-dev.git

cd cafe-dev

Estructura del proyecto

index.html

css/

  styles.css
  
Dockerfile

README.md


Construcción de la imagen Docker

Desde la carpeta del proyecto ejecutar:

docker build -t cafe-dev .

Ejecución del contenedor

Ejecutar:

docker run -p 8080:80 cafe-dev

Luego abrir en el navegador:

http://localhost:8080


Detener el contenedor

Para detenerlo, presionar:

Ctrl + C

Repositorio en GitHub



Construcción de la imagen Docker



Contenedor ejecutándose



Página funcionando



Autor

Alejandro E. Pis  
Ingeniería de Software  
2026
