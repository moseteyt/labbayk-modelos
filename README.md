# labbayk-modelos

Archivos públicos que descarga la app **Labbayk** cuando el usuario los necesita, para no inflar el instalador.
Aquí no hay nada privado: ni claves, ni datos de usuarios.

| Carpeta | Qué es | Origen y licencia |
|---|---|---|
| `mushaf-hafs-v4/` | Letras por página del Mushaf de Medina (riwaya de Hafs) con colores de tajweed, 604 archivos `pN.woff2` (COLRv1). | Complejo del Rey Fahd para la Impresión del Noble Corán (KFGQPC), versión QPC V4 Tajweed (impresión de 1441 H), tal como la publica la Quranic Universal Library (qul.tarteel.ai). Sin modificar. |
| `tiempos/<recitador>/` | Tiempos palabra a palabra (ms) de 9 recitadores de Hafs (afasy, abdulbasit, husary, minshawi, sudais, shuraim, shatri, husary-muallim, dussary), una sura por archivo, para resaltar la palabra que suena. Las pocas palabras sin tiempo se rellenan repartiendo el hueco entre sus vecinas (`informe.json`). | API pública de Quran.com, medidos sobre el audio de quranicaudio.com que usa la app. |
| `recitacion/talqin-warsh-v1.1/` | Modelo que escucha la recitación en el móvil (Zipformer CTC en streaming, 60 sonidos, 25 MB, 8 bits) para seguirla palabra a palabra. | Talqin (huggingface.co/talqin/talqin-stream-warsh, v1.1), Apache 2.0, sin modificar (ver `ORIGEN.txt`). |
| `athan/` | Athanes que se bajan al elegirlos (Madinah, Dossari y las 6 voces en trozos: inicio, cuerpo, frase del Fajr y final). El de Makkah y el takbir siguen dentro de la app para que el athan suene siempre. | Los mismos que llevaba la app hasta la 10.8, sin modificar. |
| `fondos/` | Vídeos de fondo de la pantalla de escuchar (ralentizados, oscurecidos y cosidos para el bucle). | Pexels (licencia Pexels), editados para la app. |

La app comprueba la integridad de cada archivo con su SHA-256 antes de usarlo.
