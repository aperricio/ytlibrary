# YT Video para Kodi

<p align="center">
  <img src="img/icon.png" alt="YT Video" width="400">
</p>

YouTube en Kodi: suscripciones, canales, listas, ver más tarde, historial, recomendados y búsqueda.
 
## Reproducción
Los vídeos se reproducen a través de la versión sin cookies de YouTube: cada enlace `youtube.com/watch?v=ID` se convierte en `youtube-nocookie.com/embed/ID` antes de pasarlo a yt-dlp. Si activas «Usar mi cuenta al reproducir», se envían las cookies de tu sesión.
 
Con el vídeo en marcha, la resolución se cambia en los ajustes de vídeo de Kodi (pista de vídeo).
 
## Requisitos
- Kodi 20 o superior
- yt-dlp actualizado y un motor de JavaScript (deno)
- inputstream.adaptive (sin él solo hay 360p)
 
## SteamOS / Steam Deck
Kodi suele ser un Flatpak y no puede ver tu carpeta personal. Con yt-dlp y deno en `~/.local/bin`, ejecuta en la terminal y reinicia Kodi:
 
    flatpak override --user --filesystem=~/.local/bin:ro tv.kodi.Kodi
 
Para iniciar sesión usa un `cookies.txt` o pega la cookie: desde el Flatpak no se leen las del navegador.
 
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
 
Claude ha terminado la respuesta
