# Transport Acción — Sitio web con chatbot (Gemini)

Sitio con pestañas, botón fijo "← Inicio" y chatbot en la esquina inferior derecha conectado a Gemini.
Si Gemini no responde (sin key o error), el chat usa automáticamente la base local con las mismas reglas.

## Publicar en GitHub Pages
1. Crea un repositorio público en GitHub y sube: `index.html`, `config.js`, `knowledge.md`, `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. En 1–2 min tu sitio queda en `https://TU-USUARIO.github.io/TU-REPO/`.

## Conectar Gemini
1. Crea una API key en https://aistudio.google.com/apikey
2. Pégala en `config.js`: `window.GEMINI_API_KEY = "TU_KEY";`
3. **Protege la key** (es visible en el sitio): en https://console.cloud.google.com/apis/credentials abre la key →
   *Application restrictions: Websites* → agrega `https://TU-USUARIO.github.io/*` →
   *API restrictions: Generative Language API* → Save.
4. Abre el chat: el encabezado debe decir **"Con Gemini · información aprobada"**.
