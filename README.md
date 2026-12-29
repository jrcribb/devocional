# Devocional

La aplicación se abre en devocional.html y no requiere compilación. Para trabajar con el catálogo editable, sirve la carpeta por HTTP. Por ejemplo, ejecuta `python -m http.server 8765 --bind 127.0.0.1` desde la carpeta y abre http://127.0.0.1:8765/devocional.html.

Al iniciar con conexión y al recuperarla se solicita defaults.json. Si la descarga falla, se conserva el último catálogo válido guardado en el navegador o, en el primer uso, el incluido en el HTML. La lista readings contiene las lecturas con su URL. La lista prayers contiene las oraciones completas en source, en el formato de Contrapunto. Cada entrada tiene un id estable, un name y un booleano visible. Al abrir directamente desde disco, el navegador puede bloquear la solicitud del JSON contiguo. Si se distribuye de esa manera, actualiza también esa copia al cambiar el JSON.

La botonera lateral permanece visible de forma predeterminada. En Configuración → Catálogo visible se eligen las lecturas y oraciones disponibles. Guardar cambios conserva las preferencias en el almacenamiento del navegador. Las entradas ocultas siguen disponibles en Configuración.

El lector de oraciones presenta las intervenciones del guía (G/) y la respuesta (R/) en dos paneles. Admite títulos y texto común (T/). Toca la mitad derecha o izquierda, desliza horizontalmente o utiliza las flechas del teclado para cambiar de pantalla. El botón de regreso y Escape vuelven a la lista de oraciones.

Las lecturas web conservan la extracción, las vistas previas, los ajustes de presentación y la caché de Read4Me. Su disponibilidad depende del sitio de origen, las bibliotecas externas y los servicios de extracción.
