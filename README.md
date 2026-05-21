# Sistema de Gestión de Biblioteca Escolar 

Este es un sistema web para la administración y control de una biblioteca escolar (basado en el colegio Andrés Manjón). El proyecto está desarrollado en **PHP** (procedimental/preparado con `mysqli`), **MySQL**, **HTML5** y **CSS3**, ofreciendo una interfaz limpia y estructurada mediante diseño responsivo y controlado por roles.

## Características Principales 

* **Gestión de Roles y Seguridad:** Control de acceso y sesiones según el tipo de usuario: Administrador (1), Profesor (2) y Alumno (3).
* **Control de Préstamos:** Interfaz dedicada para que los administradores y profesores busquen libros disponibles y asignen préstamos a los alumnos utilizando su código de carnet.
* **Catálogo de Libros:** Visualización dinámica de libros organizados por categorías con tarjetas interactivas e indicadores de disponibilidad.
* **Gestión de Alumnado:** Módulo para dar de alta a nuevos estudiantes (con asignación de curso, credenciales y código de carnet) y visualización del listado completo del alumnado con control de sanciones.
* **Historial y Perfiles:** Vista personalizada para el usuario donde se detalla su información general y el estado actual de sus préstamos activos o retrasados.

## Tecnologías Utilizadas 

* **Backend:** PHP 8.x (Manejo de sesiones, sentencias preparadas contra inyección SQL).
* **Base de Datos:** MySQL / MariaDB (`sistemabiblioteca`).
* **Frontend:** HTML5, CSS3 (Fuentes e iconos personalizados, diseño modular).
