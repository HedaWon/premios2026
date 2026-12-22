# Gala de Premios del Año 2026

Aplicación web en un único archivo HTML (`index.html`) para gestionar una gala de premios con votaciones previas y votaciones en tiempo real.

## Estructura

- `index.html` — Aplicación completa (HTML, CSS, Tailwind por CDN y JavaScript).
- `.gitignore` — Archivos ignorados por Git.

## Modos de uso

- **Inicio**: `index.html`
- **Votación móvil**: `index.html?modo=votar`
- **Gala en TV (16:9)**: `index.html?modo=tv`

## Ejecución en local

Al no requerir paso de compilación, puedes abrir `index.html` directamente o levantarlo con un servidor local para probar mejor `BroadcastChannel`, cámara y URLs:

```powershell
# Con Python
python -m http.server 8000

# O con Node.js
npx serve .
```

Luego accede a `http://localhost:8000`.

## Sincronización y datos

- **En local (mismo navegador/origen)**: `localStorage` + `BroadcastChannel`.
- **En la nube (opcional)**: preparado para Firebase Auth + Firestore si se definen `__firebase_config`, `__app_id` y `__initial_auth_token`.

## Publicación en GitHub Pages

Desde el repositorio `HedaWon/premios2026`:

1. Sube tus cambios a la rama `main`.
2. Ve a **Settings → Pages**.
3. Selecciona **Deploy from a branch** → rama `main` y carpeta `/ (root)`.
4. La gala quedará disponible en `https://hedawon.github.io/premios2026/`.
