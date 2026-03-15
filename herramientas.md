### Herramientas de desarrollo del Sistema de Gestión de Alquileres

Se utilizarán las siguientes tecnologías:
* **Backend**: Django (Python)
* **Frontend**: React (JavaScript con Vite)
* **Base de datos**: PostgreSQL
* **Autenticación**: JWT + Refresh Token (djangorestframework-simplejwt)
* **PWA y Offline**: vite-plugin-pwa + Workbox + Background Sync
* **Generación de PDF**: WeasyPrint
* **Almacenamiento de imágenes**: Almacenamiento del servidor
* **Hosting**: Frontend en Vercel + Backend y Base de datos en Render
* **Diseño responsive**: Tailwind CSS

**Backend: Django (Python):** Django es la mejor opción ya que el lenguaje es más fácil de entender y permite implementar rápidamente la lógica de negocio (para cálculo automático de precios por temporada, validación de fechas y conflictos de reservas). El equipo domina Python, lo que acelera el desarrollo y reduce errores. Es gratuito, y puede soportar las funciones relacionadas con la generación de contratos PDF.

**Frontend: React + Vite (JavaScript):** Es el más recomendado para estudiantes con conocimientos en JavaScript. Permite crear los calendarios interactivos (FullCalendar) y es ideal para integrar fácilmente PWA. Es gratuito al 100 %, cumple con las necesidades de despliegue final del curso y soporta Service Worker nativo para modo offline y sincronización automática.

**Base de datos: PostgreSQL:** PostgreSQL es la opción recomendada sobre MySQL para este proyecto porque evita problemas de compatibilidad con Django, además, maneja de forma nativa consultas complejas de fechas y rangos (esencial para evitar dobles reservas), es fácil de aprender gracias a su sintaxis SQL estándar y completamente gratuita en Neon (modelo de almacenamiento gratuito en la nube).

**Autenticación: JWT + Refresh Token (djangorestframework-simplejwt): **  La autenticación con JWT y refresh tokens prioriza la seguridad y evita estar llamando la base de datos cada que se haga una consulta. El plugin djangorestframework-simplejwt cumple esta función y se integra fácilmente con Django. Además es gratuito, y soporta PWA al almacenar tokens de forma segura en localStorage.

**PWA y Offline: vite-plugin-pwa + Workbox + Background Sync: **  Ya que se requiere una app que no dependa de siempre de conexión a internet, se optó por explorar estas herramientas que se acoplan a las tecnologías del back y el front-end. También permiten que se sincronice automáticamente las reservas al reconectar. Se utilizará Vite-plugin-pwa, con Workbox que maneja la memoria caché y Background Sync para la sincronización.

**Generación de PDF: WeasyPrint: **  WeasyPrint es la mejor librería gratuita para Django porque convierte plantillas HTML en PDF de alta calidad bajo demanda, sin necesidad de almacenar archivos. Regenerar el contrato cada vez que se solicita es ligero y evitará costos de almacenamiento. 

**Almacenamiento de imágenes: Almacenamiento del servidor: ** Se optó por subir las las fotos de los ítems del inventario a las carpetas del servidor debido a que no se cuenta con un servicio de almacenamiento de la nube gratuito, y es la opción más simple.

**Hosting: Frontend en Vercel + Backend en Render y Bases de Datos en Neon: ** Se identificó que estos servicios eran los más viables, son herramientas gratuitas y soportan las tecnologías que se utilizarán. Vercel es perfecto para React + PWA (despliegue instantáneo y HTTPS), pero no soporta Django. Render maneja Django y Neon permite tener una BD postgres sin necesidad de suscribirse a planes adicionales o con temor de que se pierda la información por inactividad.

**Diseño responsive: Tailwind CSS: **  permite crear interfaces modernas y totalmente responsive, se integra perfectamente con React y evita la sobrecarga de Bootstrap.