# Instrucciones de Uso y Despliegue para Pulse Hair Studio

Esta landing page premium ha sido construida con Astro, diseñada para ser rápida, limpia y altamente optimizada.

## 1. Cómo Editar Contenido del Sitio

Toda la información clave de la landing page está centralizada en un solo archivo para evitar tocar componentes de React o Astro innecesariamente.

Para editar la información, abre el archivo:
`src/data/site.ts`

### Cambiar textos y datos principales
En `site.ts`, encontrarás la constante `siteData`. Simplemente cambia el texto dentro de las comillas.
Ejemplo:
```typescript
name: "Pulse Hair Studio",
phone: "301 4756694",
address: "Nueva Dirección 123",
```

### Modificar servicios y precios
Dentro del mismo archivo `site.ts`, busca el array `services`. Puedes añadir, quitar o modificar los servicios:
```typescript
services: [
  { name: "Corte Clásico", price: "$35.000", image: "/images/service-cut.jpg" },
  // ... añade o modifica aquí
]
```

### Cambiar Testimonios o Diferenciales
Edita los arrays `testimonials` y `features` en el mismo archivo de la misma forma, preservando la estructura de las llaves `{ ... }`.

### Actualizar Enlaces de Redes
Edita el objeto `socialLinks` en `site.ts` y coloca el enlace de Instagram o Facebook. Si agregas nuevas redes, también deberás añadir el ícono SVG correspondiente en el archivo `src/components/Footer.astro`.

## 2. Cómo Cambiar Imágenes

Las imágenes actualmente usan placeholders o rutas preparadas. Para colocar fotos reales:

1. Agrega tus imágenes en formato `.jpg`, `.png` o `.webp` dentro de la carpeta `public/images/`.
2. Asegúrate de que los nombres coincidan con los que están en `site.ts` (ej: `hero-barber.jpg`, `service-cut.jpg`, `gallery-studio.jpg`).
3. Astro las cargará automáticamente en toda la web.

Para el logo del Header o Footer principal, puedes reemplazar las etiquetas de texto `<h3>PULSE</h3>` en `Footer.astro` por una etiqueta `<img>` apuntando a tu logo en `public/images/logo.png`.

## 3. Despliegue en Vercel (Paso a Paso)

El proyecto está 100% optimizado para Vercel como un sitio web estático hiper rápido.

### Vía GitHub (Recomendado)
1. Crea un repositorio en tu cuenta de GitHub.
2. Sube los archivos de este proyecto a tu repositorio.
3. Inicia sesión en [Vercel.com](https://vercel.com).
4. Haz clic en **"Add New..." > "Project"**.
5. Conecta tu cuenta de GitHub y selecciona el repositorio de la landing page.
6. Vercel detectará automáticamente que es un proyecto **Astro**.
7. Deja las configuraciones por defecto (`Build Command: npm run build`, `Output Directory: dist`).
8. Haz clic en **"Deploy"**. En 1 minuto tu web estará en vivo con un link provisional.

### Vía Vercel CLI (Desde la consola)
Si prefieres hacerlo directo desde tu computadora:
1. Instala Vercel globalmente: `npm i -g vercel`
2. Ejecuta el comando: `vercel` en la raíz del proyecto (`c:/Users/david/Desktop/NEGOCIOS/barberia`).
3. Sigue los pasos en la terminal.
4. Cuando todo esté listo y probado, ejecuta `vercel --prod` para desplegar la versión final en producción.

## 4. Ejecutar Localmente

Si quieres ver la página y probar los cambios en tu computadora antes de subirla o entregarla, abre una terminal en la carpeta del proyecto y ejecuta:

1. `npm install` (Para instalar dependencias).
2. `npm run dev` (Para encender el servidor de prueba local).
3. Abre la dirección `http://localhost:4321` en tu navegador para ver la web en vivo. Cuando guardes cambios, la página se actualizará automáticamente.
