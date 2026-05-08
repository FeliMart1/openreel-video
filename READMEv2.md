
# OpenReel Video

## Descripción
Editor de video profesional directamente en el navegador, 100% del lado del cliente. Sin instalaciones ni subidas a la nube, garantizando total privacidad y rendimiento acelerado por hardware.

## Objetivo del proyecto
Proveer una alternativa de código abierto a herramientas como CapCut, utilizando tecnologías web modernas (WebGPU, WebCodecs, React) para ofrecer edición de video 4K gratuita sin depender de software externo costoso.

## Instrucciones básicas de uso
1. Clonar el repositorio.
2. Instalar dependencias usando Node.js 18+:
   ```bash
   pnpm install
   ```
3. Iniciar el entorno de desarrollo:
   ```bash
   pnpm dev
   ```
4. Abrir en el navegador (Chrome/Edge recomendado): `http://localhost:5173`

## Ejemplos
Como es una aplicación web de uso visual, el flujo de trabajo básico es:
```bash
# Ejemplo del flujo completo de instalación y construcción
git clone [https://github.com/Augani/openreel-video.git](https://github.com/Augani/openreel-video.git)
cd openreel-video
pnpm install
pnpm build
pnpm preview
```