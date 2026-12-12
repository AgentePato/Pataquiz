# Pataquiz

Kahoots propios para clase: se presenta en el proyector y el alumnado juega desde el móvil.

## Jugar

- **Presentar:** abre la web en el ordenador del proyector, elige un kahoot y pulsa *Presentar*. Sale un código de sala y un QR.
- **Jugar:** cada alumno escanea el QR (o entra en la web, pulsa *Jugar con un código* y mete el código) y escribe su nombre.

No hace falta cuenta. La conexión entre móviles usa PeerJS y la web funciona con GitHub Pages.

## Perfil VIP (Very Important Pato)

La web pública solo deja **presentar** kahoots y **jugar con un código**. Para crear, editar o importar kahoots,
pulsa el botón **VIP** del pato médico (arriba a la derecha): es el perfil de administrador.
De momento no tiene contraseña. El modo VIP se recuerda en ese navegador hasta que pulsas **Salir del modo VIP**.

## Crear y subir kahoots (desde el perfil VIP)

- **Crear kahoot** abre un editor. Lo que guardes queda como borrador en ese navegador.
- **Importar** acepta un `.json` de Pataquiz o un Excel (la plantilla de Kahoot o una hoja con columnas *Pregunta*, *Respuesta 1*…*Respuesta 4*, *Tiempo*, *Correcta*).
- Para tenerlo publicado en cualquier ordenador: **Descargar .json** y súbelo a la carpeta `kahoots/` (Add file → Upload files). Aparece solo en «Publicados».

## Formato del .json

```json
{
  "titulo": "Mi kahoot",
  "descripcion": "Opcional",
  "tema": "navidad",
  "tiempo": 20,
  "barajar": true,
  "preguntas": [
    {
      "pregunta": "¿Qué órgano está en el hipocondrio derecho?",
      "respuestas": ["Hígado", "Bazo", "Apéndice", "Colon"],
      "correcta": 1,
      "tiempo": 30
    }
  ]
}
```

- `correcta` empieza a contar en 1. Para varias correctas: `[1, 3]`.
- `tema`: `"clasico"` o `"navidad"` (con nieve y villancicos indios).

## Música del tema Navidad
Al **presentar** un kahoot con tema Navidad aparece abajo a la izquierda un reproductor pequeño con los villancicos
indios de [Vindaloo Singh](https://www.youtube.com/@VindalooSingh) (vídeos de YouTube incrustados): empieza por
*Sleigh Ride* («ringa linga linga ding dong») y sigue con Jingle Bell Rock, Feliz Navidad, Last Christmas, All I Want
For Christmas Is You, Jingle Bells, Santa Claus Is Coming To Town, Rockin' Around The Christmas Tree, Let It Snow y
We Wish You A Merry Christmas, en bucle y al 40 % de volumen. Solo suena en la pantalla que presenta, no en los móviles.
Se puede pasar de canción, pausar o quitar la música (se recuerda en ese navegador). La lista está en `VILLANCICOS`,
al principio del script de `index.html`.
- `tiempo` por pregunta es opcional; si no está, usa el general.
- Con `barajar` las respuestas salen en orden aleatorio en cada partida.
