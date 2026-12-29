# DIRVUS ORBIT SHOP — Fear of God Essentials 3D

Tienda web estática con perchero 3D interactivo, inspección 360° de prendas, emblema 3D y cierre de pedido directo por WhatsApp (`+52 56 4670 5001`).

## Estructura

- `index.html` — Aplicación principal (HTML + CSS + Three.js ES Module).
- `assets.js` — Fotografías recortadas de frente y espalda empacadas para carga inmediata (funciona tanto en Vercel como en local).
- `og-image.jpg` — Imagen de vista previa al compartir el enlace por WhatsApp o redes.
- `vercel.json` — Configuración lista para despliegue estático y caché en Vercel.

## Subir a GitHub y publicar en Vercel

### 1. Subir a GitHub

Crea un repositorio vacío en [github.com/new](https://github.com/new) (por ejemplo `dirvus-orbit-shop`) y ejecuta dentro de esta carpeta:

```bash
git remote add origin https://github.com/TU_USUARIO/dirvus-orbit-shop.git
git push -u origin main
```

*(O bien abre esta carpeta desde **GitHub Desktop** y haz clic en **Publish repository**).*

### 2. Conectar con Vercel

1. Entra a [vercel.com/new](https://vercel.com/new) e inicia sesión con tu cuenta de GitHub.
2. Selecciona el repositorio `dirvus-orbit-shop` y haz clic en **Import**.
3. Deja `Framework Preset` en **Other** (no requiere comando de build) y pulsa **Deploy**.
