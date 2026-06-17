# Plan de Evidencia — Project Boy Academy

Archivos para subir a Netlify vía GitHub.

## Archivos

| Archivo | Uso |
|---|---|
| `index.html` | Página pública — comparte este link con los 22 leads |
| `panel.html` | Panel privado tuyo — no compartas, pega el link de Netlify ahí |
| `setting.html` | Guion de setting personalizado por lead |
| `setting-general.html` | Guion de setting general (versión sin personalizar) |

## Instrucciones para subir a Netlify

### Paso 1 — GitHub
1. Crea un repo en github.com (privado si quieres)
2. Sube los 4 archivos html a la raíz del repo

### Paso 2 — Netlify
1. Entra a netlify.com
2. "Add new site" → "Import an existing project" → GitHub
3. Selecciona el repo
4. Build command: dejar vacío
5. Publish directory: dejar vacío (o poner `/`)
6. Deploy

### Paso 3 — usar el link
1. Netlify te da un link tipo `https://nombre-random.netlify.app`
2. El link público que mandas a los leads es el de `index.html` — o sea solo: `https://nombre-random.netlify.app`
3. Abre `panel.html` y pega ese link arriba — los mensajes y botones de WhatsApp se llenan solos

## Privacidad
- `index.html` — seguro para compartir (cada quien solo ve su plan con su contraseña)
- `panel.html`, `setting.html`, `setting-general.html` — solo tú
