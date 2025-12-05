# Welcome to React Router!

A modern, production-ready template for building full-stack React applications using React Router.

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/remix-run/react-router-templates/tree/main/default)

## Features

- 🚀 Server-side rendering
- ⚡️ Hot Module Replacement (HMR)
- 📦 Asset bundling and optimization
- 🔄 Data loading and mutations
- 🔒 TypeScript by default
- 🎉 TailwindCSS for styling
- 📱 **PWA (Progressive Web App)** - Instalable y funciona offline
- 📖 [React Router docs](https://reactrouter.com/)

## Getting Started

### Installation

Install the dependencies:

```bash
npm install
```

### Development

Start the development server with HMR:

```bash
npm run dev
```

Your application will be available at `http://localhost:5173`.

## Building for Production

Create a production build:

```bash
npm run build
```

## Deployment

### Docker Deployment

To build and run using Docker:

```bash
docker build -t my-app .

# Run the container
docker run -p 3000:3000 my-app
```

The containerized application can be deployed to any platform that supports Docker, including:

- AWS ECS
- Google Cloud Run
- Azure Container Apps
- Digital Ocean App Platform
- Fly.io
- Railway

### DIY Deployment

If you're familiar with deploying Node applications, the built-in app server is production-ready.

Make sure to deploy the output of `npm run build`

```
├── package.json
├── package-lock.json (or pnpm-lock.yaml, or bun.lockb)
├── build/
│   ├── client/    # Static assets
│   └── server/    # Server-side code
```

## PWA (Progressive Web App)

Esta aplicación está configurada como PWA, lo que significa que:

- ✅ Puede instalarse en dispositivos móviles y de escritorio
- ✅ Funciona offline con caché inteligente
- ✅ Optimizada para SEO
- ✅ Experiencia de aplicación nativa

### Configuración de Iconos

Para completar la configuración PWA, necesitas agregar los siguientes iconos en la carpeta `public/`:

- `pwa-192x192.png` (192x192 píxeles)
- `pwa-512x512.png` (512x512 píxeles)
- `apple-touch-icon.png` (180x180 píxeles)

Puedes usar el archivo `public/icon-base.svg` como base y convertirlo a PNG en los tamaños requeridos usando herramientas como:

- [RealFaviconGenerator](https://realfavicongenerator.net/)
- [PWA Builder Image Generator](https://www.pwabuilder.com/imageGenerator)

### Probar la PWA

1. Ejecuta `npm run dev`
2. Abre la aplicación en Chrome/Edge
3. Abre las herramientas de desarrollador (F12)
4. Ve a la pestaña "Application" > "Service Workers"
5. Verifica que el service worker esté registrado
6. En la barra de direcciones, verás el icono de instalación

## Styling

This template comes with [Tailwind CSS](https://tailwindcss.com/) already configured for a simple default starting experience. You can use whatever CSS framework you prefer.

---

Built with ❤️ using React Router.
