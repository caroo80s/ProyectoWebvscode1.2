linea agregada por carolina
linea agregada desde github por caro
# Atelier · Academia de Baile

Sitio web de una academia de **tango y ballet** en Medellín, hecho con **Bootstrap 5.3.9 descargado** (sin CDN).

- **Taller:** Landing Page (página de aterrizaje) con framework, Tecnología en Análisis y Desarrollo de Software (competencia HTML-CSS-GIT-Framework)

## Cómo abrirlo

Doble clic en `index.html`. No necesita internet ni instalar nada: Bootstrap, las fuentes y las fotos están dentro de la carpeta.

**Usuario de prueba:** `admin` · **Contraseña:** `baile2026`

## Estructura

```text
ProyectoWeb/
├── index.html                 Inicio: carrusel, bienvenida, disciplinas y panel con la tabla (después del login)
├── nosotros.html              Historia, misión, visión y objetivos
├── productos.html             Clases (servicios): tarjetas, precios y galería en carrusel
├── contacto.html              Formulario: nombre, correo, teléfono y mensaje
├── registro.html              Registro de usuarios con validación
├── css/
│   ├── bootstrap.min.css      Bootstrap 5.3.9 (descargado, no se modifica)
│   └── estilos.css            Estilos propios: colores, fuentes, diseño y animaciones
├── js/
│   ├── bootstrap.bundle.min.js  JavaScript de Bootstrap 5.3.9 (incluye Popper)
│   └── funciones.js             JavaScript propio: login, tabla, registro y contacto
├── fonts/                     Playfair Display y Montserrat (licencia OFL)
├── img/                       Fotografías y favicon
├── README.md
└── .gitignore
```

## Cómo se conecta Bootstrap

1. En [getbootstrap.com](https://getbootstrap.com/) → *Download* → *Compiled CSS and JS* se descarga el zip.
2. Del zip se copian `bootstrap.min.css` a la carpeta `css/` y `bootstrap.bundle.min.js` a la carpeta `js/`.
3. En el `<head>` de cada página va primero `css/bootstrap.min.css` y después `css/estilos.css`, para que los estilos propios puedan cambiar los de Bootstrap.
4. Antes de `</body>` va primero `js/bootstrap.bundle.min.js` y después `js/funciones.js`, porque el JavaScript propio usa Bootstrap (por ejemplo, para cerrar la ventana modal).

## Componentes de Bootstrap usados

| Componente | Dónde se ve |
| --- | --- |
| Navbar (con menú desplegable) | Las 5 páginas |
| Modal | Inicio de sesión, en las 5 páginas |
| Cards | Disciplinas (inicio) y clases (productos) |
| Carousel | Portada (inicio) y galería (productos) |
| Forms (con validación) | Login, contacto y registro |
| Tables | Panel de estudiantes (inicio, después del login) |
| Grid System | Todas las secciones (`container`, `row`, `col-...`) |

## Cómo funciona el JavaScript

- **Login:** el formulario de la ventana modal revisa el usuario de prueba o los usuarios registrados. Si es correcto, guarda la sesión y muestra el panel.
- **Panel:** la tabla se llena con el listado `ESTUDIANTES` usando `insertRow()` e `insertCell()`. Tiene botones para registrar un usuario y cerrar sesión.
- **Registro:** valida los seis campos con los estilos de Bootstrap (`was-validated`), revisa que las contraseñas coincidan y que el usuario no exista, y lo guarda.
- **Contacto:** valida el formulario y muestra un aviso de mensaje enviado.

No hay servidor: los usuarios y la sesión se guardan en el navegador con `localStorage`. Es una demostración; en un sitio real las contraseñas se guardarían cifradas en un servidor.

## Git y GitHub

Ramas del proyecto: `main`, `develop` y `carolina`.

```bash
# 1. Crear el repositorio local y el primer commit
git init
git add .
git commit -m "Primera versión del sitio de la academia de baile con Bootstrap"

# 2. Conectar con GitHub (cambia la URL por la de tu repositorio)
git branch -M main
git remote add origin https://github.com/TU-USUARIO/academia-baile.git
git push -u origin main

# 3. Crear las ramas develop y carolina
git checkout -b develop
git push -u origin develop
git checkout -b carolina
git push -u origin carolina

# 4. Trabajar en la rama carolina y luego unir los cambios
git add .
git commit -m "Describe aquí el cambio"
git push
git checkout develop
git merge carolina
git push
git checkout main
git merge develop
git push

# 5. Traer a tu computador los cambios que estén en GitHub
git pull
```

## Créditos

- Bootstrap 5.3.9: licencia MIT.
- Fuentes Playfair Display y Montserrat: licencia SIL Open Font License (ver `fonts/LICENCIA-FUENTES.txt`).
- Fotografías de Pexels, recortadas y comprimidas para la web.
- Atelier es una academia ficticia, creada para el taller.
