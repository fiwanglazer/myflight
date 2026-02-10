# MyFlight ✈️

**Tu copiloto narrativo. Sabe lo que vas a sentir antes de despegar.**

## Arquitectura

```
myflight/
├── index.html        ← Frontend (HTML + CSS + JS, todo en un archivo)
├── api/
│   └── flight.js     ← Serverless function (proxy a AeroDataBox)
├── vercel.json       ← Configuración de Vercel
├── package.json
└── README.md
```

## Cómo funciona

1. El usuario introduce un número de vuelo (ej: IB3170)
2. El frontend llama a `/api/flight?number=IB3170&date=2026-02-11`
3. La serverless function llama a AeroDataBox (API key secreta en servidor)
4. AeroDataBox devuelve: origen, destino, tipo de avión, horarios
5. El frontend llama a Open-Meteo (API pública) para meteorología
6. Se genera el briefing personalizado

**Fallback:** Si la API no está disponible, usa una base de datos local de 6 vuelos + meteorología simulada.

## Despliegue en Vercel (paso a paso)

### 1. Crear cuenta en GitHub
- Ve a [github.com](https://github.com) y crea una cuenta gratuita
- Crea un repositorio nuevo llamado `myflight`
- Sube todos los archivos de esta carpeta al repositorio

### 2. Obtener API Key de AeroDataBox
- Ve a [rapidapi.com](https://rapidapi.com)
- Crea cuenta gratuita
- Busca "AeroDataBox"
- Suscríbete al plan gratuito (300 calls/mes)
- Copia tu API Key (la encontrarás en el header "X-RapidAPI-Key")

### 3. Desplegar en Vercel
- Ve a [vercel.com](https://vercel.com) y haz login con tu cuenta de GitHub
- Click "New Project"
- Importa tu repositorio `myflight`
- En **Environment Variables**, añade:
  - `AERODATABOX_KEY` = tu API key de RapidAPI
- Click "Deploy"
- En 30 segundos tendrás tu app en `myflight-xxx.vercel.app`

### 4. (Opcional) Dominio personalizado
- En Vercel, ve a Settings → Domains
- Añade `myflight.es` o el dominio que quieras (desde ~10€/año)

## Desarrollo local

```bash
# Instalar Vercel CLI
npm i -g vercel

# Configurar variable de entorno
echo "AERODATABOX_KEY=tu_api_key" > .env

# Ejecutar en local
vercel dev
```

Abre `http://localhost:3000`

## Modo offline

Si abres `index.html` directamente en el navegador (sin servidor):
- Los vuelos predefinidos (IB3170, VY1001, etc.) funcionan con datos simulados
- La API de vuelos y meteorología no estará disponible
- Útil para demos y desarrollo del frontend

## APIs utilizadas

| API | Uso | Coste |
|-----|-----|-------|
| AeroDataBox | Datos de vuelo (origen, destino, avión) | Gratis 300 calls/mes |
| Open-Meteo | Meteorología (nubes, viento, temperatura) | Gratis, sin límite |

## Próximos pasos

- [ ] Refinar pistas operativas de más aeropuertos
- [ ] Mejorar contenido narrativo con más eventos del avión
- [ ] Añadir mapa visual de la ruta
- [ ] PWA manifest para instalar en home screen
- [ ] Historico de briefings del usuario
