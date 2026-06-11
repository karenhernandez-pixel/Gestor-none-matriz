# Gestor de Riesgos Habi — con Neon PostgreSQL

## Arquitectura

```
[React + Vite]  →  [Express API]  →  [Neon PostgreSQL]
  :5173               :3001
```

## 1. Crear la tabla en Neon

Abre la consola SQL en https://console.neon.tech y ejecuta el contenido de `server/init.sql`:

```sql
CREATE TABLE IF NOT EXISTS riesgos (
  id            SERIAL PRIMARY KEY,
  alcance       TEXT,
  macroarea     TEXT,
  area          TEXT,
  subarea       TEXT,
  proceso       TEXT,
  nombre_riesgo TEXT,
  descripcion   TEXT,
  creado_en     TIMESTAMPTZ DEFAULT NOW()
);
```

## 2. Arrancar el backend

```bash
cd server
npm install
# Crea un archivo .env con tu DATABASE_URL (ya viene con las credenciales reales)
node --watch index.js   # o: npm run dev
```

## 3. Arrancar el frontend

```bash
# en la raíz del proyecto
npm install
npm run dev
```

## Variables de entorno

| Archivo | Variable | Valor |
|---------|----------|-------|
| `server/.env` | `DATABASE_URL` | Connection string de Neon |
| `server/.env` | `PORT` | `3001` (por defecto) |
| `.env` (raíz) | `VITE_API_URL` | `http://localhost:3001` |

## Endpoints de la API

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/riesgos` | Lista todos los riesgos |
| GET | `/api/procesos` | Lista única de procesos |
| POST | `/api/riesgos` | Inserta un riesgo nuevo |

## Para producción

Sube el backend a Railway, Render, o Fly.io y cambia `VITE_API_URL` en el frontend al dominio del servidor.
