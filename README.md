# Notas CAPSyN

App web instalable (PWA) para redactar notas de supervisión: escribes tus apuntes, una IA los acomoda en el formato, tú revisas y exportas a Word.

Todo corre en tu navegador. No hay servidor ni base de datos: las notas se guardan solo en tu dispositivo.

## Subirla a GitHub Pages (gratis)

1. Entra a [github.com](https://github.com) y crea una cuenta si no tienes.
2. Pulsa **New repository**. Nómbralo, por ejemplo, `notas-capsyn`. Déjalo **Public** y crea el repositorio.
3. Pulsa **uploading an existing file** y arrastra **todo el contenido** de esta carpeta (`index.html`, `sw.js`, `manifest.webmanifest`, la carpeta `icons` y `.nojekyll`). Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)** y guarda.
5. Espera un par de minutos. Tu app quedará en `https://TU-USUARIO.github.io/notas-capsyn/`.

El repositorio es público, pero el código no contiene datos de pacientes ni llaves. Las notas y tu API key se quedan en tu navegador.

## Instalarla en el celular

- **Android (Chrome):** menú ⋮ → *Instalar app*.
- **iPhone (Safari):** botón Compartir → *Agregar a inicio*.
- **Computadora (Chrome o Edge):** ícono de instalar en la barra de direcciones.

## Conectar la IA (gratis con Gemini)

1. Entra a [aistudio.google.com/apikey](https://aistudio.google.com/apikey) y crea una API key.
2. En la app abre **Ajustes**, elige **Gemini** y pega la key.
3. Escribe tu nombre en **Datos del formato**.

Si Google responde que el modelo no existe, la app busca sola uno disponible para tu llave y lo cambia. También puedes verlos en **Ajustes → Buscar modelos disponibles**.

También puedes usar Claude (de pago por uso) o la opción **Plantilla sin IA**.

La key se guarda solo en este dispositivo. Como la app no tiene servidor, la key viaja desde tu navegador directo al proveedor. No la compartas ni uses la app en una computadora ajena.

## Privacidad

- A la IA solo se envían tus apuntes, las observaciones que marcaste y las frases textuales. No se envían el expediente, las fechas ni tu nombre.
- Los nombres que escribas en **Nombres que no deben salir de este dispositivo** se cambian por claves antes de enviar y se restauran al recibir la respuesta. El nombre del formato también se oculta.
- Con la capa gratuita de Gemini, Google puede usar lo que envías para mejorar sus productos. No incluyas datos que identifiquen a la persona.
- Confirma con tu coordinación qué permiten sobre usar IA con información clínica.

## Sesión y fecha sin errores

- Eliges al paciente de una lista. La app llena expediente y género, y propone el **número de sesión siguiente** y el **sábado siguiente** a la última nota.
- El número de sesión es un selector que marca cuáles ya están registradas. La fecha tiene botones con los últimos sábados, y los que ya usaste con ese paciente aparecen tachados.
- Si repites un número o una fecha, o el orden no cuadra, sale un aviso con un botón para corregirlo. Las notas con conflicto se marcan en la lista y Word pide confirmación antes de descargar.
- Si abres una nota nueva y sales sin escribir nada, se elimina sola para que no ocupe un número de sesión.

## Cómo evita inventar cosas

- Lo que la IA reconstruye como diálogo termina con **[parafraseado]**.
- Lo que propone y tú no dijiste (ánimo, actitud, reacciones) termina con **[confirmar]**.
- Las frases que escribes en *Frases textuales* se copian sin cambios.
- Al exportar, la app avisa si quedan marcas pendientes. En Word salen resaltadas en amarillo.

La nota es un borrador asistido. Tú la revisas y la firmas.

## Respaldo

Tus notas viven en el navegador. Si borras los datos del sitio o cambias de teléfono se pierden. En **Ajustes → Respaldo** puedes descargar un archivo y restaurarlo después.

## Actualizar la app

Si cambias `index.html`, sube también `sw.js` con el número de `VERSION` aumentado (`notas-capsyn-v2`, `v3`…). Así los dispositivos que ya la instalaron toman la versión nueva.
