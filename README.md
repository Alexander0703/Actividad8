📚 Biblioteca de Normandía
HTML5
Static Website
Sitio web estático para la Biblioteca de Normandía que permite explorar el catálogo de libros, registrarse como miembro y contactar con la biblioteca.
🎯 Características
- Página de Inicio — Presentación y bienvenida.
- Catálogo de Libros — Tabla con 8 libros y su disponibilidad.
- Sistema de Registro — Formulario para nuevos usuarios.
- Información de Contacto — Ubicación y medios de contacto integrados con Google Maps.
🚀 Comenzar
Prerrequisitos
- Navegador web moderno.
- Servidor web local opcional para pruebas (Live Server, Python http.server, etc.).
Instalación
git clone https://github.com/Alexander0703/Actividad8.git
cd Actividad8


Abre index.html en tu navegador o sirve el proyecto localmente:
# con Python 3
python -m http.server 8000
# luego abre http://localhost:8000


📁 Estructura del proyecto
biblioteca-normandia/
├── index.html          # Página principal
├── catalogo.html       # Catálogo de libros
├── registro.html       # Formulario de registro
├── contacto.html       # Información de contacto
├── biblioteca.jpg  # Imagen de la biblioteca
├── mapa.jpeg       # Mapa de ubicación
└── README.md           # Este archivo


🖥️ Páginas
index.html
Descripción: Página principal con bienvenida, imagen representativa y navegación a las demás secciones.
Elementos clave: barra de navegación, resumen de la biblioteca, enlace al catálogo.
catalogo.html
Descripción: Tabla con 8 libros que incluye Título, Autor, Género y Estado.
Estados posibles: Disponible; Prestado; En reparación; Reservado.
registro.html
Descripción: Formulario para crear cuentas de miembro.
Campos: Nombre de usuario; Correo electrónico; Contraseña; Aceptación de normas.
contacto.html
Descripción: Información de contacto y mapa de ubicación con enlace a Google Maps.
Elementos clave: Dirección, teléfono, correo, imagen del mapa y enlace a la ubicación en Google Maps.

🛠️ Tecnologías utilizadas
- HTML5 — Estructura semántica.
- Enlaces y navegación — Sistema de páginas estáticas.
- Formularios HTML — Registro de usuarios.
- Tablas HTML — Organización del catálogo.
- Enlaces externos — Integración con Google Maps.

📈 Próximas mejoras
- Añadir estilos con CSS para diseño responsivo.
- Implementar validación y feedback en formularios con JavaScript.
- Añadir sistema de búsqueda y filtrado del catálogo.
- Implementar reservas y gestión de préstamos.
- Mover datos del catálogo a un archivo JSON para carga dinámica.

👥 Contribuciones
Guía rápida para contribuir:
- Haz Fork del repositorio.
- Crea una rama para tu feature: git checkout -b feature/nombre-feature.
- Haz commits claros: git commit -m "feat: descripción corta".
- Empuja tu rama: git push origin feature/nombre-feature.
- Abre un Pull Request describiendo los cambios.
Aporta mejoras en accesibilidad, estilos, validación o datos del catálogo.

📄 Licencia y contacto
Licencia: MIT — ver archivo LICENSE en el repositorio.
Repositorio: https://github.com/Alexander0703/Actividad8.git
Contacto: GitHub: @Alexander0703

⭐ Si te gusta este proyecto, dale una estrella en GitHub.
