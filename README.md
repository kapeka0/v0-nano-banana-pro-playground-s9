# Nano Banana Pro Playground
s
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/kpk000s-projects/v0-nano-banana-pro-playground-s9)
[![Built with v0](https://img.shields.io/badge/Built%20with-v0.app-black?style=for-the-badge)](https://v0.app/chat/vUPd24RIxJB)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org)

Nano Banana Pro es una herramienta gratuita de generacion y edicion de imagenes con IA, impulsada por **Google Gemini 3 Pro Image** a traves del **Vercel AI Gateway**.

---

## Caracteristicas

- **Texto a imagen** -- Genera imagenes de alta calidad a partir de descripciones de texto.
- **Edicion de imagenes con IA** -- Sube una o dos imagenes y transformalas con instrucciones en lenguaje natural.
- **Multiples relaciones de aspecto** -- Soporta 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, 5:4, 4:5 y 21:9.
- **Historial de generaciones** -- Almacena las generaciones anteriores de forma persistente con IndexedDB.
- **Visor a pantalla completa** -- Navega entre generaciones con teclado o gestos tactiles.
- **Drag & drop y paste global** -- Arrastra o pega imagenes (archivos o URLs) directamente en la interfaz.
- **Soporte HEIC** -- Convierte automaticamente imagenes HEIC/HEIF de dispositivos Apple.
- **PWA-ready** -- Instalable como aplicacion nativa con manifest.json.
- **Panel redimensionable** -- En escritorio, ajusta el ancho del panel de entrada/salida arrastrando el divisor.
- **Atajos de teclado** -- `Ctrl/Cmd + Enter` para generar, `Ctrl/Cmd + C` para copiar, `Ctrl/Cmd + D` para descargar.

## Stack tecnologico

| Capa          | Tecnologia                                                                 |
| ------------- | -------------------------------------------------------------------------- |
| Framework     | [Next.js 16](https://nextjs.org) (App Router)                             |
| UI            | [React 19](https://react.dev), [Tailwind CSS 4](https://tailwindcss.com)  |
| Componentes   | [shadcn/ui](https://ui.shadcn.com), [Radix UI](https://radix-ui.com)      |
| IA            | [Vercel AI SDK](https://sdk.vercel.ai) + Vercel AI Gateway                |
| Modelo        | Google Gemini 3 Pro Image (`google/gemini-3-pro-image`)                    |
| Shaders       | [@paper-design/shaders-react](https://github.com/paper-design/shaders)    |
| Tipografia    | Inter (sans) + JetBrains Mono (mono) via `next/font/google`               |
| Analytics     | [Vercel Analytics](https://vercel.com/analytics)                           |
| Deploy        | [Vercel](https://vercel.com)                                               |

## Requisitos previos

- Node.js 18+
- pnpm (recomendado) o npm
- Una clave de API del Vercel AI Gateway (`AI_GATEWAY_API_KEY`)

## Inicio rapido

```bash
# 1. Clonar el repositorio
git clone https://github.com/kapeka0/v0-nano-banana-pro-playground-s9.git
cd v0-nano-banana-pro-playground-s9

# 2. Instalar dependencias
pnpm install

# 3. Configurar variables de entorno
cp .env.example .env.local
# Edita .env.local y agrega tu AI_GATEWAY_API_KEY

# 4. Iniciar el servidor de desarrollo
pnpm dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Variables de entorno

| Variable             | Requerida | Descripcion                                     |
| -------------------- | --------- | ----------------------------------------------- |
| `AI_GATEWAY_API_KEY` | Si        | Clave de API del Vercel AI Gateway              |

## Estructura del proyecto

```
app/
  api/
    check-api-key/route.ts   # Verifica si la API key esta configurada
    generate-image/route.ts   # Endpoint principal de generacion de imagenes
  layout.tsx                  # Layout raiz con metadata SEO y fuentes
  page.tsx                    # Pagina principal
components/
  image-combiner/             # Componente principal de la app
    hooks/                    # Custom hooks (upload, generation, aspect ratio, history)
    index.tsx                 # Orquestador principal
    input-section.tsx         # Panel de entrada (prompt + imagenes)
    output-section.tsx        # Panel de salida (imagen generada)
    generation-history.tsx    # Historial de generaciones
    fullscreen-viewer.tsx     # Visor de imagenes a pantalla completa
    global-drop-zone.tsx      # Zona de drop global
    how-it-works-modal.tsx    # Modal informativo
    types.ts                  # Tipos TypeScript compartidos
  ui/                         # Componentes shadcn/ui
public/
  manifest.json               # Configuracion PWA
  og-image.jpg                # Open Graph image
```

## API

### `POST /api/generate-image`

Acepta `FormData` con los siguientes campos:

| Campo        | Tipo     | Descripcion                                          |
| ------------ | -------- | ---------------------------------------------------- |
| `mode`       | string   | `"text-to-image"` o `"image-editing"`                |
| `prompt`     | string   | Descripcion o instruccion (max 5000 caracteres)      |
| `aspectRatio`| string   | Relacion de aspecto deseada                          |
| `image1`     | File     | (Solo edicion) Primera imagen                        |
| `image2`     | File     | (Solo edicion) Segunda imagen opcional               |
| `image1Url`  | string   | (Solo edicion) URL de la primera imagen              |
| `image2Url`  | string   | (Solo edicion) URL de la segunda imagen              |

**Respuesta exitosa:**

```json
{
  "url": "data:image/png;base64,...",
  "prompt": "...",
  "description": "..."
}
```

## Scripts disponibles

| Comando        | Descripcion                        |
| -------------- | ---------------------------------- |
| `pnpm dev`     | Inicia el servidor de desarrollo   |
| `pnpm build`   | Compila para produccion            |
| `pnpm start`   | Inicia el servidor de produccion   |
| `pnpm lint`    | Ejecuta ESLint                     |

## Despliegue

El proyecto esta configurado para despliegue automatico en Vercel. Cada push a `main` genera un nuevo deploy.

Para desplegar manualmente:

1. Conecta tu repositorio en [vercel.com](https://vercel.com)
2. Agrega la variable de entorno `AI_GATEWAY_API_KEY`
3. Vercel detectara automaticamente que es un proyecto Next.js

## Licencia

Este proyecto fue creado con [v0.app](https://v0.app) por Vercel.
