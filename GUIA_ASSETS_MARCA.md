# Guía rápida: subir assets visuales de marca en Replit

Esta guía te ayuda a cargar logo, favicon, tipografías e imágenes para que funcionen bien en un proyecto web desplegado en Replit (como `betterflyknowledgecenter.replit.app`).

## 1) Estructura recomendada de carpetas

Crea una carpeta pública para archivos estáticos (si no existe):

```txt
public/
  brand/
    logo.svg
    logo-dark.svg
    favicon.ico
    og-image.png
    bg-hero.jpg
```

> Regla práctica: todo lo que esté en `public/` debe poder abrirse directo por URL.

---

## 2) Cómo referenciar los assets

Usa rutas absolutas desde la raíz del sitio:

- Logo: `/brand/logo.svg`
- Favicon: `/brand/favicon.ico`
- Open Graph: `/brand/og-image.png`

### Ejemplo HTML

```html
<link rel="icon" href="/brand/favicon.ico" />
<img src="/brand/logo.svg" alt="Betterfly" />
<meta property="og:image" content="https://betterflyknowledgecenter.replit.app/brand/og-image.png" />
```

### Ejemplo React/Vite

```jsx
<img src="/brand/logo.svg" alt="Betterfly" />
```

No uses rutas relativas frágiles como `../assets/logo.svg` para branding global.

---

## 3) Tipografías de marca

Si tienes archivos `.woff2`, súbelos también a `public/brand/fonts/` y declara `@font-face`:

```css
@font-face {
  font-family: "Betterfly Sans";
  src: url("/brand/fonts/BetterflySans-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

---

## 4) Checklist para que funcionen en producción

1. Nombres en minúscula y sin espacios (`logo-dark.svg`).
2. Formatos correctos:
   - Logos: `svg`
   - Fotos: `jpg/webp`
   - Transparencias: `png/webp`
3. Referencias con `/brand/...` (no rutas locales de tu PC).
4. Verifica manualmente cada URL en el navegador:
   - `https://betterflyknowledgecenter.replit.app/brand/logo.svg`
5. Fuerza recarga para evitar caché (`Ctrl/Cmd + Shift + R`).

---

## 5) Buenas prácticas para marca

- Define 2 versiones de logo: claro y oscuro.
- Agrega un `og-image.png` (1200x630) para compartir en redes.
- Mantén un mini sistema de diseño en CSS con variables:

```css
:root {
  --brand-primary: #00bfa6;
  --brand-secondary: #0b132b;
  --brand-accent: #ffd166;
}
```

---

## 6) Errores comunes y solución rápida

- **404 en imágenes:** archivo no está en `public/` o nombre no coincide exactamente.
- **Se ve en dev pero no en deploy:** ruta relativa incorrecta; cámbiala por `/brand/...`.
- **Favicon no cambia:** limpia caché del navegador.

---

## 7) Flujo recomendado en Claude + Replit

1. Crea carpeta `public/brand/`.
2. Sube ahí tus assets oficiales.
3. Reemplaza referencias en el código por rutas `/brand/...`.
4. Publica y prueba URLs directas de assets.
5. Ajusta tamaños/compresión si el sitio carga lento.

Con esto, tus assets de marca quedan estables y reutilizables en todo el proyecto.
