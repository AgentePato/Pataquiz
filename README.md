# Pataquiz

Kahoots propios para clase: se presenta en el proyector y el alumnado juega desde el móvil.

## Jugar

- **Presentar:** abre la web en el ordenador del proyector, elige un kahoot y pulsa *Presentar*. Sale un código de sala y un QR.
- **Jugar:** cada alumno escanea el QR (o entra en la web, pulsa *Jugar con un código* y mete el código) y escribe su nombre.

No hace falta cuenta. La conexión entre móviles usa PeerJS y la web funciona con GitHub Pages.

## Panel VIP (Very Important Pato)

La web pública solo deja **presentar** kahoots y **jugar con un código**. Para crear, editar, importar,
publicar o borrar kahoots hay que entrar en el panel VIP con el botón del pato médico (arriba a la derecha).

- **Llave VIP:** como la web es estática, una contraseña escrita en ella se podría leer en el código.
  Por eso la llave es un token de GitHub con permiso para escribir en este repositorio. Se crea una vez en
  [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new):
  *Only select repositories* → `Pataquiz`, y en *Repository permissions* → *Contents* → **Read and write**.
- La llave se queda guardada en ese navegador. En un ordenador compartido, pulsa **Salir del modo VIP** al acabar.
- **Publicar** sube el `.json` a `kahoots/` y actualiza `kahoots/index.json` directamente desde la web.
  En un par de minutos lo ve todo el mundo.
- **Borradores:** lo que guardes como borrador o importes (`.json` o Excel: plantilla de Kahoot o columnas
  *Pregunta*, *Respuesta 1*…*Respuesta 4*, *Tiempo*, *Correcta*) se queda solo en ese navegador hasta que lo publicas.
- También se puede seguir subiendo un `.json` a mano a la carpeta `kahoots/` (Add file → Upload files).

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
- `tema`: `"clasico"` o `"navidad"` (con nieve).
- `tiempo` por pregunta es opcional; si no está, usa el general.
- Con `barajar` las respuestas salen en orden aleatorio en cada partida.
