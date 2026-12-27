# Mi Journal de Trading

Diario de trading que se instala como app en la PC y el celular, con los datos sincronizados entre dispositivos usando Firebase (gratis).

## 1. Crear el proyecto en Firebase
1. Entra a https://console.firebase.google.com con tu cuenta de Google y toca **Agregar proyecto**. Ponle un nombre (por ejemplo `mi-journal`). Puedes desactivar Google Analytics.
2. **Authentication**: menú *Compilación* > *Authentication* > **Comenzar** > pestaña *Sign-in method* > **Correo electrónico/contraseña** > actívalo (solo la primera opción) > **Guardar**.
3. **Firestore**: *Compilación* > *Firestore Database* > **Crear base de datos** > elige una ubicación cercana > modo **producción** > **Habilitar**.
4. En Firestore, pestaña **Reglas**: borra lo que haya, pega el contenido de `firestore.rules` y toca **Publicar**.
5. **App web**: en la rueda de *Configuración del proyecto* > *Tus apps* > icono `</>` (Web) > ponle un nombre > **Registrar app**. Te muestra un bloque `firebaseConfig`: copia esos valores.

## 2. Poner tus datos en `config.js`
Abre `config.js` y reemplaza cada valor `TU-...` por el que te dio Firebase (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId).

## 3. Subir a GitHub y publicar
1. Sube a la raíz de tu repositorio: `index.html`, `config.js`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`.
   (`firestore.rules` y este README son opcionales).
2. En el repositorio: **Settings** > **Pages** > *Branch* `main` y carpeta `/ (root)` > **Save**.
3. Espera 1 o 2 minutos. Tu diario quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
4. Por si acaso, en Firebase: *Authentication* > *Settings* > *Authorized domains* > **Add domain** y agrega `TU-USUARIO.github.io`.

## 4. Instalarlo
- **PC:** abre el enlace en Chrome o Edge y toca el icono de instalar de la barra de direcciones.
- **Celular:** abre el enlace y usa **Añadir a pantalla de inicio** (iPhone: desde Safari con el botón Compartir; Android: desde Chrome con el menú de tres puntos).

## 5. Primer uso
1. En la pantalla de entrada toca **Crear cuenta** con tu correo y una contraseña. Usa **la misma** en todos tus dispositivos.
2. Para pasar tus datos actuales: en tu diario anterior toca **Ver respaldo** y copia el texto. En el nuevo toca **Restaurar respaldo**, pega y vuelve a tocar el botón.
3. Anota algo en la PC y abre el celular: debe aparecer. Los cambios se ven al volver a abrir la app o a los pocos segundos de tenerla abierta.

## Notas
- Las fotos se guardan dentro de cada registro, comprimidas. Cada registro admite unas dos o tres fotos normales; si una foto es demasiado pesada, la app avisa que no pudo guardar.
- Si cambias archivos en GitHub y no ves el cambio, cierra y abre la app (o recarga).
- Sigue existiendo **Ver respaldo**: úsalo de vez en cuando como copia extra.
