# Plan Salomé · Guía de instalación

Archivos (todos en la misma carpeta, rutas relativas):
`index.html` · `sw.js` · `manifest.webmanifest` · `icon-180.png` · `icon-192.png` · `icon-512.png`

---

## 1. Subir a GitHub Pages (5 min)

1. En github.com: **New repository** → nombre, por ejemplo `plan-salome` → **Public** → *Create repository*.
2. **Add file → Upload files** → arrastra los 6 archivos (no hace falta subir esta guía) → **Commit changes**.
3. **Settings → Pages** → *Source: Deploy from a branch* → Branch **main** / carpeta **/(root)** → **Save**.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/plan-salome/`.
5. **Instalar en iPhone:** abre el enlace en **Safari** → botón Compartir → **Agregar a pantalla de inicio**. En Android/Chrome: menú ⋮ → *Instalar app*.

> ⚠️ En iPhone, la app instalada en la pantalla de inicio guarda sus datos **aparte** de Safari. Elige el perfil y configura la sincronización **dentro de la app instalada**, no en la pestaña de Safari.

---

## 2. Sincronización gratis con Firebase (5 min)

### A. Crear el proyecto
1. Entra a <https://console.firebase.google.com> con una cuenta de Google → **Crear proyecto** (ej. `plan-salome`). Puedes desactivar Google Analytics.
2. **Compilación → Realtime Database → Crear base de datos** → ubicación `us-central1` → **Comenzar en modo bloqueado**.
3. **Compilación → Authentication → Comenzar → Método de acceso → Anónimo → Habilitar → Guardar.**
4. (Recomendado) **Authentication → Configuración → Dominios autorizados → Agregar dominio:** `TU-USUARIO.github.io`.

### B. Reglas de seguridad
En **Realtime Database → Reglas**, borra todo, pega esto y haz clic en **Publicar**:

```json
{
  "rules": {
    "plans": {
      "$plan": {
        ".read":  "auth != null && $plan.length >= 12",
        ".write": "auth != null && $plan.length >= 12",
        "logs": {
          "$sid": { ".validate": "$sid.matches(/^[wt][0-9]{1,2}$/)" }
        }
      }
    }
  }
}
```

Con estas reglas nadie puede listar los planes y solo entra quien conoce el **código del plan** (funciona como una contraseña compartida). En la nube solo se guardan los reportes de las sesiones: no hay nombres completos, ni fotos, ni datos de contacto.

### C. Copiar la configuración
**⚙️ Configuración del proyecto → General → Tus apps → ícono `</>` (Web)** → registra la app (sin Hosting) → copia el bloque `firebaseConfig`. **Debe incluir `databaseURL`**. Si no aparece, cópiala desde la parte de arriba de la página de Realtime Database (`https://….firebaseio.com` o `….firebasedatabase.app`).

Tienes dos formas de usarlo:

- **Opción 1 (la más fácil, sin tocar código):** en cada teléfono abre la app → ⚙️ **Ajustes → Sincronización** → pega el bloque en *Configuración de Firebase*.
- **Opción 2 (pegarlo una sola vez para todos):** en `index.html`, busca la línea
  `const FIREBASE_CONFIG=null;`
  y reemplázala por:
  `const FIREBASE_CONFIG={apiKey:"…",authDomain:"…",databaseURL:"…",projectId:"…",appId:"…"};`
  Luego sube el archivo de nuevo y cambia la versión del caché (sección 3).
  La `apiKey` de Firebase no es secreta: identifica el proyecto, y la seguridad la dan las reglas y el código del plan.

### D. Conectar los 3 teléfonos
1. En el teléfono de Thomas: **Ajustes → Código del plan → Generar** (ej. `salome-k3x9…`) → **Guardar y conectar**. Si quieres, crea aquí el PIN de entrenador.
2. Envía ese código **por mensaje privado** al papá. En el teléfono de Salomé y en el del papá: **Ajustes → pega el mismo código → Guardar y conectar.**
3. La píldora de arriba debe decir **"Sincronizado"**. Si en la piscina no hay señal, la app sigue funcionando y sube los reportes cuando vuelva la conexión.

---

## 3. Si modificas la app: actualizar la versión del caché

Cada vez que cambies `index.html` (u otro archivo):

1. Abre `sw.js` y cambia la línea 4:
   `const CACHE = 'plan-salome-v1';` → `'plan-salome-v2'` (después v3, v4…).
2. Sube los archivos cambiados **junto con `sw.js`**.
3. En los teléfonos: abre la app con internet, ciérrala por completo y ábrela otra vez. La versión anterior se borra sola.

> La clave de almacenamiento local `plan-salome-5sem.v1` **no se cambia**: los registros se conservan entre versiones.

---

## 4. Íconos
Ya vienen listos (`icon-180.png` para iPhone y `icon-192/512.png` para Android, incluido el formato *maskable*). Si quieres cambiarlos, reemplaza los PNG manteniendo **los mismos nombres y tamaños exactos** (180×180, 192×192 y 512×512, fondo sin transparencia) y sube la versión del caché.

## 5. Cosas útiles
- **Fecha de inicio:** por defecto la semana 1 empieza el **lunes 14 de diciembre de 2026**. El entrenador puede cambiarla en Ajustes y el cambio se sincroniza.
- **Respaldo:** Ajustes → *Exportar respaldo (JSON)*. Al importar, la app valida rangos, fechas y textos, y descarta lo que no reconoce.
- **PIN de entrenador:** es un filtro sencillo para que nadie entre por error al modo entrenador. No es una seguridad bancaria.
- **Videos:** los enlaces están en `index.html`, dentro de `const VIDEOS={…}` (nombre del ejercicio → URL), por si quieres reemplazar alguno.
