# YT Video para Kodi

[English](README.md)

YouTube en Kodi: suscripciones, canales, listas, ver más tarde, historial, recomendados y búsqueda.

## Requisitos
- Kodi 20 o superior
- yt-dlp actualizado y un motor de JavaScript (deno)
- inputstream.adaptive (sin él solo hay 360p)

## Instalación
Desde el repositorio https://aperricio.github.io/kodi-addons/ (instala `repository.aperricio` y luego YT Video), o desde el zip.

## Iniciar sesión
Ajustes → Cuenta → Iniciar sesión desde el navegador. Las cookies se guardan solo en el perfil del addon.

## Listas
Al pulsar un vídeo de una lista se reproduce la lista desde ahí, y el siguiente se prepara por adelantado. Puede quedar una pausa corta entre vídeos. Se muestran hasta 500.

## Calidad
Por defecto se pregunta al reproducir. En Ajustes → Reproducción se puede fijar una máxima; ahí están también códec, 60 fps y HDR.
En el menú contextual de un vídeo está «Reproducir eligiendo calidad».
H.264 llega normalmente hasta 1080p; 1440p y 4K van en VP9 o AV1.
