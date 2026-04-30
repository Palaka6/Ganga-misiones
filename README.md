[Readme.txt](https://github.com/user-attachments/files/27243153/Readme.txt)
🦉 Misiones Ganga Ortega - Boda Cabo de Gata
Misiones Ganga Ortega es una aplicación web interactiva diseñada para la boda de Pepe y María en Cabo de Gata (2026). Inspirada en la estética y mecánicas de gamificación de Duolingo, la app invita a los invitados a completar misiones fotográficas y vídeos divertidos para "mantener la racha" y compartirlos con los novios.

✨ Características Principales
Estética "Duo-style": Interfaz limpia, fuentes redondeadas (Nunito) y botones con efecto 3D ("pushed-down").

Misiones Aleatorias: El sistema selecciona automáticamente un reto de entre diferentes categorías (Cabo de Gata, Choque de Culturas, Gastronomía, etc.).

Integración con la Nube: Al aceptar un reto, redirige directamente a un enlace de Dropbox para subir el contenido multimedia.

Gamificación Real: Barra de progreso dinámica, contador de racha (streak) y animaciones de victoria ("Ganga on fire").

Pasaporte de Agente: Al completar los 6 retos, los usuarios pueden generar y descargar un "Pasaporte de Agente" personalizado en formato imagen (PNG).

Persistencia Local: El progreso y el nombre del usuario se guardan en el navegador (localStorage).

🛠️ Tecnologías Utilizadas
HTML5 / CSS3 (Tailwind CSS): Estructura y diseño responsivo optimizado para móviles.

JavaScript (ES6+): Lógica del juego y gestión de estados.

Canvas Confetti: Para los efectos de celebración al completar misiones.

html2canvas: Para convertir el pasaporte HTML en una imagen descargable.

FontAwesome: Iconografía temática.

SVG Dinámico: El avatar de "Ganga" está construido íntegramente con vectores para una carga ultra rápida.

🚀 Instalación y Uso
Al ser una aplicación frontend-only, no requiere de un servidor de backend:

Clona o descarga el archivo .html.

Abre el archivo en cualquier navegador moderno.

Configuración: Para cambiar el destino de las fotos, edita la constante DROPBOX_URL en el bloque de <script>.

JavaScript
const DROPBOX_URL = "TU_NUEVO_ENLACE_AQUI";
🎮 Flujo del Usuario
Registro: El invitado introduce su nombre de agente.

Dashboard: Se presentan 6 misiones aleatorias (una por categoría).

Ejecución: El usuario hace clic en "Cumplir Reto", se le informa del destino de la foto y se abre la nube.

Progreso: La barra aumenta y el contador de racha se actualiza.

Victoria: Al llegar a 6/6, se desbloquea el botón "Descargar Pasaporte" para compartir en redes sociales.

📂 Estructura de Retos (Categorías)
El sistema cuenta con una base de datos de retos categorizados:

u1: Localización (Cabo de Gata).

u2: Interacción entre culturas (Murcia, Italia, Córdoba, etc.).

u3: Retos lingüísticos y humor.

u4: Gastronomía y brindis.

u5: Poses y fotos grupales creativas.

u6: "Caza" de invitados y momentos especiales.

Nota: Esta aplicación fue creada con fines recreativos para la boda de Pepe y María. ¡Que no se pierda la racha! 🔥
