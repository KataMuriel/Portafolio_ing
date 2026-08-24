# Mi Portafolio — Katherine Rebolledo

Sitio web de portafolio personal desarrollado para la actividad evaluativa
**"Mi Portafolio"** (RA1 — Desarrollo Web II, IPCHILE). Aplica HTML5, CSS,
Bootstrap, formularios validados, JavaServer Pages (JSP) conectado a una
base de datos, y control de versiones con Git/GitHub.

## 1. Estructura del proyecto

```
mi-portafolio/
├── index.html            Página de inicio
├── proyectos.html         Listado de proyectos (versión estática)
├── habilidades.html       Habilidades técnicas
├── experiencia.html       Línea de tiempo de experiencia
├── contacto.html          Formulario de contacto + boletín
├── css/
│   ├── reset.css          Normaliza estilos entre navegadores
│   └── styles.css         Estilos propios (colores, tipografía, responsivo)
├── js/
│   └── main.js            Validación de formularios, año dinámico, contador
├── img/                   Imágenes/placeholders en SVG
└── jsp/                   Versión DINÁMICA (JSP + base de datos)
    ├── proyectos.jsp       Lista de proyectos leída desde la BD
    ├── contacto.jsp        Guarda el formulario de contacto en la BD
    ├── db/
    │   └── schema.sql      Crea y llena las tablas SQLite
    └── WEB-INF/
        ├── web.xml
        └── conexion.jspf   Fragmento con la conexión JDBC reutilizable
```

Las páginas `.html` funcionan solas, abriendo `index.html` en el navegador
(no requieren servidor). La carpeta `jsp/` es la parte dinámica y sí
requiere un servidor Java (ver punto 3).

## 2. Ver el sitio estático

Opción rápida: abrir `index.html` con doble clic.

Opción recomendada (para que las rutas relativas y `fetch` funcionen igual
que en un servidor real):

```bash
cd mi-portafolio
python3 -m http.server 8000
# abrir http://localhost:8000 en el navegador
```

## 3. Poner en marcha la parte JSP (opcional, para la parte dinámica)

Esta parte demuestra el uso de JSP conectado a una base de datos. Se eligió
**SQLite** por ser "una base de datos sencilla": es un solo archivo, no
necesita instalar un servidor de base de datos aparte.

Pasos:

1. Instalar **Apache Tomcat** (9 o superior) y tenerlo corriendo.
2. Descargar el driver JDBC de SQLite (`sqlite-jdbc-x.x.x.jar`) desde
   https://github.com/xerial/sqlite-jdbc/releases y copiarlo a
   `jsp/WEB-INF/lib/`.
3. Crear la base de datos a partir del script incluido:
   ```bash
   cd jsp/db
   sqlite3 portafolio.db < schema.sql
   ```
   (Si no tienes `sqlite3` instalado, cualquier cliente SQLite —como la
   extensión "SQLite Viewer" o DB Browser for SQLite— puede ejecutar el
   mismo archivo `schema.sql`.)
4. Copiar la carpeta `jsp/` (incluida `db/` y `WEB-INF/`) dentro de un
   proyecto "Dynamic Web Project" de Tomcat, o directamente en
   `webapps/mi-portafolio/` de Tomcat.
5. Acceder a `http://localhost:8080/mi-portafolio/proyectos.jsp` y a
   `contacto.jsp` (este último se llama automáticamente al enviar el
   formulario de `contacto.html`).

Si no cuentas con Tomcat instalado, el código igual sirve como evidencia
del conocimiento de JSP + JDBC: los archivos `.jsp` están comentados
explicando cada bloque (conexión, consulta con `PreparedStatement`,
manejo de errores).

## 4. Decisiones de diseño

- **CSS Reset propio (`reset.css`)**: se aplicó antes que Bootstrap para
  partir de una base predecible (márgenes en cero, `box-sizing: border-box`,
  imágenes responsivas por defecto) y luego dejar que Bootstrap y
  `styles.css` construyan el diseño final sin sorpresas entre navegadores.
- **Paleta de colores**: azul oscuro (`#2b3a67`) como color de marca/menú,
  coral (`#ff6b6b`) como acento para botones y llamados a la acción, y
  turquesa (`#4ecdc4`) como color secundario, buscando un contraste
  suficiente para accesibilidad (AA) sobre fondo blanco y sobre el navbar.
- **Bootstrap 5 vía CDN**: se usó para la barra de navegación responsiva
  (`navbar-expand-md`), el sistema de grillas (`row`/`col`), tarjetas de
  proyecto y clases de formulario, priorizando velocidad de desarrollo y
  consistencia visual; los estilos propios (`styles.css`) se cargan
  después para personalizar colores, tarjetas y la línea de tiempo sin
  pelear con las clases de Bootstrap.
- **Mobile-first / diseño responsivo**: la grilla de Bootstrap más un
  `@media` propio para ajustar el hero y el espaciado en pantallas
  pequeñas (`max-width: 767.98px`).
- **Multipágina en vez de SPA**: se optó por páginas HTML separadas
  (inicio, proyectos, habilidades, experiencia, contacto) porque refleja
  mejor el enfoque del curso (HTML5 + JSP tradicional) y facilita mapear
  cada Resultado de Aprendizaje a un archivo concreto.
- **SQLite para la parte JSP**: se prefirió sobre MySQL/PostgreSQL por ser
  "una base de datos sencilla" que no exige levantar un servidor de base
  de datos aparte, ideal para un proyecto académico.

## 5. Desafíos encontrados y cómo se resolvieron

- **Orden de carga de CSS**: al mezclar un reset propio con Bootstrap,
  algunos estilos de Bootstrap se sobrescribían sin querer. Se resolvió
  fijando el orden `reset.css` → Bootstrap (CDN) → `styles.css`, dejando
  los estilos propios siempre al final.
- **Validación de formularios sin backend disponible en desarrollo**: para
  probar la experiencia de usuario sin depender de Tomcat, se usó el
  patrón `needs-validation` de Bootstrap junto con `js/main.js`, que valida
  con las reglas nativas de HTML5 (`required`, `type="email"`, `minlength`)
  y muestra mensajes de error/éxito en pantalla; el `action` del formulario
  ya apunta a `jsp/contacto.jsp` para cuando se despliegue en un servidor
  real.
- **Evitar inyección SQL en `contacto.jsp`**: en lugar de concatenar los
  parámetros del formulario directamente en el SQL, se usó
  `PreparedStatement` con parámetros `?`, y además se validan los datos en
  el servidor (no solo en el navegador) antes de guardarlos.
- **Reutilizar la conexión a la base de datos**: para no repetir el mismo
  código JDBC en cada `.jsp`, se extrajo a un fragmento incluible
  (`WEB-INF/conexion.jspf`) que se importa con `<%@ include %>`.

## 6. Control de versiones (Git/GitHub)

El proyecto ya tiene un historial de commits por etapa (ver `git log --oneline`):

1. `Estructura HTML5 inicial del portafolio (página de inicio)`
2. `Agrega páginas HTML5: proyectos, habilidades, experiencia y contacto`
3. `Estilos: CSS reset y hoja de estilos propia responsiva`
4. `Formularios HTML5 con validación (JS + patrón Bootstrap)`
5. `Implementa contenido dinámico con JSP conectado a base de datos SQLite`
6. `Agrega documentación del proyecto (README)`
7. `Agrega botón flotante 'volver arriba' con scroll suave` (rama `feature/boton-volver-arriba`)
8. `Fusiona rama feature/boton-volver-arriba en main`

La rama `feature/boton-volver-arriba` se usó para desarrollar una mejora
(botón "volver arriba") por separado y luego integrarla a `main` con un
merge, tal como pide la actividad ("realiza commits regulares y utiliza
ramas").

### Cómo subir este repositorio a tu cuenta de GitHub

El repositorio ya está inicializado localmente (`git init`) con todos los
commits. Para publicarlo en GitHub:

1. Crea un repositorio vacío en GitHub (sin README, sin .gitignore, sin
   licencia — para evitar conflictos con lo que ya existe aquí).
2. Copia la URL del repositorio (HTTPS o SSH).
3. En la carpeta del proyecto, ejecuta:
   ```bash
   git remote add origin <URL-de-tu-repositorio>
   git push -u origin main
   git push origin feature/boton-volver-arriba
   ```

Para seguir trabajando con nuevas ramas y commits:

```bash
git checkout -b nombre-de-tu-rama
# ... hacer cambios ...
git add .
git commit -m "Descripción del cambio"
git push origin nombre-de-tu-rama
```

## 7. Mapeo con la rúbrica de la actividad

| Criterio de la rúbrica         | Dónde se evidencia |
|---------------------------------|---------------------|
| Conocimiento técnico            | HTML5 semántico, `reset.css`, Bootstrap, JSP + JDBC, commits en Git |
| Creatividad e innovación        | Paleta de colores propia, tarjetas con hover, línea de tiempo de experiencia |
| Calidad del trabajo             | Código comentado, estructura de carpetas clara, formularios validados |
| Cumplimiento de objetivos       | Las 6 instrucciones de la actividad están cubiertas (ver secciones 1-6 de este README) |
