# LinguaLive — Traductor en vivo

Aplicación web para traducir voz en tiempo real durante reuniones (Zoom, Meet, Teams) u otras conversaciones. No necesita instalación de servidor ni backend: es HTML/CSS/JS puro, funciona en cualquier hosting estático.

## Qué hace

- Reconocimiento de voz continuo (Web Speech API): al activar el micrófono, escucha y transcribe sin detenerse hasta que lo apagas manualmente. Si el navegador corta el reconocimiento por inactividad (comportamiento normal de algunos navegadores), la app lo reinicia sola de inmediato.
- Traducción automática en vivo de cada frase reconocida, usando la API pública y gratuita MyMemory (sin necesidad de clave). Soporta inglés, español y varios idiomas más.
- Lectura en voz alta opcional de la traducción (texto a voz).
- Transcripción en pantalla con marca de tiempo, exportable a `.txt`.
- "Modo flotante": en Chrome o Edge de escritorio abre la app en una ventana pequeña que permanece visible sobre otras aplicaciones (usa la Document Picture-in-Picture API).
- Instalable como aplicación (PWA): desde el navegador puedes "Instalar app" para que abra en su propia ventana, sin barra de direcciones.

## Cómo desplegarla (elige una opción, todas son gratuitas)

1. **Netlify**: entra a app.netlify.com/drop y arrastra esta carpeta completa. Te da una URL en segundos.
2. **Vercel**: `vercel` desde esta carpeta con la CLI, o sube la carpeta desde el panel web.
3. **GitHub Pages**: sube estos archivos a un repositorio y activa GitHub Pages apuntando a la raíz.
4. **Uso local**: puedes abrir `index.html` directamente en Chrome, aunque algunas funciones (Service Worker, permisos de micrófono en algunos navegadores) funcionan mejor servidas por HTTPS.

Importante: mantén los 5 archivos (`index.html`, `manifest.json`, `icon.svg`, `sw.js`) juntos en la misma carpeta al desplegar.

El micrófono solo funciona en conexiones **HTTPS** (o `localhost`), por requisito de seguridad de los navegadores — todos los servicios de la lista anterior ya sirven en HTTPS por defecto.

## Cómo usarla en una reunión de Zoom

- **Para traducir lo que tú dices**: simplemente activa el micrófono dentro de LinguaLive y habla. No necesitas configuración extra.
- **Para traducir lo que dicen otras personas en la reunión**: un navegador no puede "escuchar" el audio interno de otra aplicación como Zoom directamente desde el micrófono. La forma real de lograrlo es enrutar el audio de salida de tu sistema hacia un micrófono virtual y seleccionar ese dispositivo virtual como entrada antes de activar el micrófono en LinguaLive:
  - Windows: [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) (gratuito).
  - Mac: [BlackHole](https://github.com/ExistentialAudio/BlackHole) (gratuito, open source).
  - Con esto, el audio de Zoom se convierte en la "entrada de micrófono" que la app escucha y traduce.

## Sobre la superposición ("overlay") sobre otras apps — léelo con atención

Fui honesto en el diseño en vez de prometer algo que la tecnología web no puede cumplir:

- El **"Modo flotante"** (Document Picture-in-Picture) sí logra una ventana que se mantiene visible sobre tus otras ventanas mientras trabajas, pero **solo en Chrome/Edge de escritorio** (Windows, Mac, Linux, ChromeOS). Es la forma más cercana a un overlay real que un sitio web puede ofrecer hoy.
- En **celulares (Android/iOS)** no existe manera de que una app web o instalada como PWA se superponga sobre otras apps del sistema. Eso solo lo puede hacer una app nativa con permisos especiales (en Android, el permiso "Dibujar sobre otras apps"; en iOS, Apple no lo permite prácticamente para apps de terceros). Si ese overlay móvil es imprescindible para tu caso de uso, se necesitaría desarrollar una app nativa (o con Flutter/React Native + módulo nativo), no una app web.
- En **Safari** y navegadores que no soportan Document Picture-in-Picture, el botón de modo flotante te avisa que no está disponible; como alternativa, puedes instalar la app como PWA y colocar su ventana al costado de Zoom.

## Sobre la traducción

Por defecto usa la API gratuita **MyMemory** (sin clave, con límite diario razonable para uso personal). Si en algún momento necesitas mayor volumen o precisión profesional, el código está aislado en la función `translateText()` dentro de `index.html`: basta con reemplazar esa función por una llamada a Google Cloud Translation, DeepL API o Azure Translator (todas requieren una clave de API propia y, por seguridad, deberían llamarse desde un pequeño backend en vez de directamente desde el navegador).

## Compatibilidad

El reconocimiento de voz (Web Speech API) funciona en Chrome, Edge y la mayoría de navegadores basados en Chromium, tanto en computadora como en Android. Safari e iOS tienen soporte limitado o nulo, así que para uso profesional en reuniones se recomienda Chrome o Edge de escritorio.
