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

## Sincronización y roles (Firebase)

La aplicación distingue entre **administradores** y **usuarios anónimos**:

- **Anónimos (invitados):** se conectan automáticamente a la gala activa y pueden votar en `?modo=votar` sin registrarse.
- **Administradores (Correo/Contraseña):** tienen acceso a `?modo=tv`, al editor de preguntas/categorías, al fotomatón, a abrir/cerrar votaciones en vivo y a reiniciar votos.

Para configurarlo en la consola de Firebase:

1. **Authentication → Sign-in method:** activa **Anónimo** y **Correo electrónico/Contraseña**.
2. **Authentication → Users:** crea manualmente la cuenta (o cuentas) de administrador con correo y contraseña.
3. **Firestore Database → Reglas:** usa estas reglas para que solo los admins puedan modificar la gala o borrar votos:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isSignedIn() {
      return request.auth != null;
    }
    function isAdmin() {
      return isSignedIn()
        && request.auth.token.firebase.sign_in_provider == 'password';
    }

    match /artifacts/{appId}/public/data/gala_config/{docId} {
      allow read: if isSignedIn();
      allow write: if isAdmin();
    }
    match /artifacts/{appId}/public/data/gala_live/{docId} {
      allow read: if isSignedIn();
      allow write: if isAdmin();
    }
    match /artifacts/{appId}/public/data/gala_votes/{voteId} {
      allow read: if isSignedIn();
      allow create, update: if isSignedIn();
      allow delete: if isAdmin();
    }
  }
}
```

## Publicación en GitHub Pages

Desde el repositorio `HedaWon/premios2026`:

1. Sube tus cambios a la rama `main`.
2. Ve a **Settings → Pages**.
3. Selecciona **Deploy from a branch** → rama `main` y carpeta `/ (root)`.
4. La gala quedará disponible en `https://hedawon.github.io/premios2026/`.
