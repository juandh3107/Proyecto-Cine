# CinePlus — Plataforma Web de Cartelera y Gestión de Usuarios

Aplicación web dinámica desarrollada en **PHP**, **HTML5** y **MySQL (PDO)** orientada a la consulta de cartelera cinematográfica y administración completa de cuentas de usuario (**CRUD**).

## Stack Tecnológico
- **Backend:** PHP 8+ con conexión **PDO** (`Conexion.php`) y consultas preparadas
- **Base de datos:** MySQL / MariaDB (`cineplus.sql`)
- **Frontend:** HTML5, CSS3 y vistas PHP modulares

## Funcionalidades Principales
- **Cartelera y Menú (`index.php`, `menu.php`):** visualización de películas almacenadas en la tabla `peliculas` con recursos gráficos (`imagenes/`).
- **Registro y Autenticación (`registro.php`, `procesar_registro.php`, `procesar_login.php`):** alta de usuarios con contraseñas cifradas (`password_hash` / `$2y$10$...`) y manejo de sesión.
- **Gestión de Perfil (`mi_cuenta.php`, `editar_perfil.php`, `procesar_edicion.php`, `eliminar_perfil.php`):** actualización de datos personales y eliminación de cuenta del lado del servidor.

## Estructura de Base de Datos (`cineplus.sql`)
- `usuarios`: cuentas registradas, teléfono, fecha de nacimiento y contraseña hasheada.
- `peliculas`: catálogo inicial con 10 títulos, género, duración, año e imagen.
- `boletos`: registro relacional de reservas/compras asociadas a usuario y película.

## Instalación Local (XAMPP / LAMP)
1. Copia el proyecto dentro de `htdocs/Proyecto-Cine` (o tu directorio web local).
2. Inicia Apache y MySQL, abre **phpMyAdmin** y crea la base de datos `cineplus`.
3. Importa el archivo [`cineplus.sql`](cineplus.sql).
4. Verifica las credenciales de conexión en [`Conexion.php`](Conexion.php) (`$host`, `$dbname`, `$usuario`, `$clave`).
5. Abre `http://localhost/Proyecto-Cine/` en tu navegador.

---
Desarrollado por **Juan Pablo Díaz Hernández** — [Portafolio](https://juanpablo-portfolio-phi.vercel.app) · [LinkedIn](https://www.linkedin.com/in/juanpablodiaz-dev/)
