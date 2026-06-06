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

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/966dfa06-1bc3-40fd-bbdc-fe907c7b3172" />


Construcción de la imagen Docker

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/ba42ff4d-081f-4367-ad6b-fe81d8d2ae16" />


Contenedor ejecutándose

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/f8b42854-5f32-4fee-9067-7020acbdbd22" />


Página funcionando

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/5bc573aa-ced1-459f-a3a7-69ccc3d3fa46" />

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/1c4df376-3417-4d0e-9793-f7aa32844399" />



Autor

Alejandro E. Pis  
Ingeniería de Software  
2026
