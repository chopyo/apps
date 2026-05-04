# Publicar este sitio en GitHub Pages

## 1) Crear el repositorio en GitHub
1. Ve a https://github.com/new
2. Nombre recomendado: `apps`
3. Crea el repo (público o privado).

## 2) Vincular tu repo local y subir
Desde este directorio (`/workspace/apps`):

```bash
git remote add origin https://github.com/TU-USUARIO/apps.git
git push -u origin work
```

## 3) Activar GitHub Pages
1. En GitHub, entra al repositorio `apps`.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `work` (o `main` si usas esa rama), carpeta `/ (root)`
4. Guarda.

## 4) URL pública esperada
GitHub mostrará la URL en esa misma pantalla. Formato típico:

- `https://TU-USUARIO.github.io/apps/`

Si cambias el nombre del repo, cambia también la última parte de la URL.
