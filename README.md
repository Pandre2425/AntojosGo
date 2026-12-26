# AntojosGo

Aplicación web y Android para encontrar qué comer en Quetzaltenango, Guatemala. Escribes lo que se te antoja ("algo picante cerca", "comida típica barata") y el asistente te muestra platillos, precios y cómo llegar al restaurante.

**[Ver la web: antojosgo.com](https://www.antojosgo.com)** | [Guía de uso con capturas](https://www.antojosgo.com/guia)

*English: AntojosGo is a web and Android app that recommends local restaurants in Quetzaltenango, Guatemala. Built with Next.js, React, TypeScript, Expo and Supabase (PostgreSQL). It is my graduation project.*

<p>
  <img src="public/guia/inicio.webp" alt="Inicio de AntojosGo con el buscador y el mapa" width="230">
  <img src="public/guia/filtros.webp" alt="Filtros de precio, preferencias y alérgenos" width="230">
  <img src="public/guia/ubicacion.webp" alt="Mapa para marcar la ubicación de una sede" width="230">
</p>

## Qué hace

**Para comensales**
- Búsqueda en lenguaje natural con un asistente que usa Gemini.
- Mapa de restaurantes, búsqueda por cercanía y filtros por precio, preferencias y alérgenos.
- Menús con fotos, reseñas y favoritos.
- Español e inglés.

**Para restaurantes**
- Registro del negocio y de sus sedes, con ubicación en el mapa y horario.
- Menú con precios, fotos, ingredientes y alérgenos.
- Respuesta a las reseñas de sus platillos.

**Para administración**
- Panel con acceso restringido y moderación de reseñas.

## Tecnologías

| Parte | Con qué está hecha |
|---|---|
| Web | Next.js 15, React 19, TypeScript, Tailwind CSS, Leaflet |
| Android | React Native, Expo y Expo Router |
| API | 31 rutas REST en Next.js, con validación de datos en Zod |
| Base de datos y cuentas | Supabase: PostgreSQL con políticas por usuario (RLS) y Auth |
| IA | Gemini, desde el servidor |
| Publicación | Vercel (web) y APK (Android) |

## Cómo está organizado

```
app/          pantallas web y API (app/api)
components/   interfaz de React
modules/      acceso a datos por área: cuentas, restaurantes, catálogo, administración
shared/       tipos y validaciones que comparten la web y el servidor
lib/server/   código que solo corre en el servidor
mobile/       app de Android con Expo
supabase/     migraciones de la base de datos
tests/        pruebas automáticas
docs/         arquitectura, seguridad y guías
```

Más detalle en [arquitectura](docs/ARCHITECTURE.md) y [seguridad](docs/SEGURIDAD.md).

## Ejecutarlo en tu computadora

Necesitas Node.js, pnpm y un proyecto de Supabase.

```bash
pnpm install --frozen-lockfile
cp .env.example .env.local   # completa la URL y la clave pública de Supabase
npm run dev                  # http://localhost:3000
```

En PowerShell, si los scripts están bloqueados, usa `npm.cmd` y `pnpm.cmd`. Para la app de Android sigue la [guía de Expo](docs/EXPO-ANDROID.md).

## Pruebas

```bash
npm test            # 67 pruebas automáticas
npm run typecheck   # revisión de tipos
```

## Estado

La web está publicada. La app de Android va por la versión 0.7.3 y se instala con un APK; todavía no está en Google Play.

## Autor

Pablo André Ruíz Enriquez, Ingeniería en Sistemas, Universidad Mariano Gálvez. Proyecto de graduación, 2026. Lo programé con apoyo de herramientas de IA (Claude Code y Google AI Studio).

[LinkedIn](https://www.linkedin.com/in/pabloandreruiz) | [GitHub](https://github.com/Pandre2425)
