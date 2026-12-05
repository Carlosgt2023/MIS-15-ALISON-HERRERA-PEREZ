INVITACIÓN WEB - XV AÑOS DE ALISON (versión mejorada)
=====================================================

ARCHIVOS
- index.html      La invitación (todo en un solo archivo).
- generador.html  Herramienta PRIVADA para crear un enlace personalizado por invitado. No la compartas.
- og-image.jpg    Imagen de vista previa para WhatsApp (el sobre sellado, sin revelar nada).

LA EXPERIENCIA
1. El invitado ve un sobre sellado con SU nombre. Toca el sello -> se rompe, el sobre se abre y suena una caja musical.
2. Entra a la invitación: pétalos cayendo, nombre dorado animado, fecha y hora.
3. El "15" se cuenta solo con confeti, luego el video, cuenta regresiva y mapa.
4. Al terminar el video aparece la invitación a confirmar. También hay formulario siempre disponible más abajo.
5. El formulario (asistencia, # de personas, mensaje) abre WhatsApp con el mensaje ya escrito.
6. Botón de música arriba a la derecha. La música baja sola mientras suena el video.

ENLACES PERSONALIZADOS (lo que más sorprende)
Abre generador.html, pega la URL donde publicaste el sitio, escribe tu lista:
    Familia Pérez, 4
    Tía Marta, 2
y obtén un enlace + botón de WhatsApp para cada uno. El sobre mostrará el nombre y
el formulario limitará los pases. También puedes armarlos a mano:
    https://TU-URL/?para=Familia%20Pérez&pases=4

DATOS CONFIGURADOS (editar en index.html, bloque CONFIG, cerca del final)
- Fecha: 19 de diciembre de 2026, 3:00 p. m. (Guatemala)
- Lugar: Restaurante Rosy, una cuadra abajo de la Municipalidad de Palín, Escuintla
- WhatsApp: 50249142596
- Video YouTube: https://www.youtube.com/shorts/VH4vM0-sVPQ
- OPCIONALES (vacíos = no se muestran): dressCode (código de vestimenta) y schedule (programa del día).

PUBLICACIÓN GRATUITA CON GITHUB PAGES
1. Crea un repositorio en https://github.com/ (ej. invitacion-xv-alison).
2. Sube TODOS los archivos de esta carpeta a la raíz del repositorio.
3. Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Tu URL será https://TU-USUARIO.github.io/invitacion-xv-alison/
5. IMPORTANTE para la vista previa en WhatsApp: en index.html cambia
       <meta property="og:image" content="og-image.jpg">
   por la URL completa:
       content="https://TU-USUARIO.github.io/invitacion-xv-alison/og-image.jpg"
   WhatsApp guarda la vista previa en caché; si cambias algo, prueba con otro enlace (?v=2).

NOTAS
- Probar: abre la URL publicada en el celular (no desde el archivo suelto: YouTube puede bloquear el video si se abre como archivo local).
- Para ver el sobre otra vez sin cerrar la pestaña, agrega ?intro al enlace.
- La música necesita que el invitado toque el sello (los navegadores no permiten sonido automático).
- El sitio es estático: no guarda datos. La confirmación se completa cuando el invitado envía el mensaje por WhatsApp.
- Respeta "reducir movimiento" del dispositivo: animaciones mínimas.
- Verifica que Google Maps y Waze identifiquen bien el restaurante antes de enviar.
