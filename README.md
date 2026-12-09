# NEXUS MUSIC

React + Vite. Búsqueda de audio con Jamendo y videos con YouTube Data API v3. Incluye filtros, reproductor, favoritos, cola local y PWA básica.

## Ejecutar
1. Instala Node.js 18+.
2. Ejecuta npm install.
3. Copia .env.example como .env y configura VITE_JAMENDO_CLIENT_ID y VITE_YOUTUBE_API_KEY.
4. Ejecuta npm run dev. Para producción: npm run build.

La PWA guarda recursos esenciales de la interfaz, no canciones ni videos. No descarga audio de YouTube. Respeta las licencias y términos de cada proveedor. Las variables VITE_* son visibles en el navegador; restringe las claves API por dominio y cuota.