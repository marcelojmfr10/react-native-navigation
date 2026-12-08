# 05-navigation-app

Navegación con Expo Router: drawer, tabs y stack.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.35
- TypeScript 5.9.2
- Tailwind CSS 3.4.19
- Expo Router 6.0.24
- NativeWind 4.2.6

## Arquitectura

- Navegadores anidados por route groups.

### Estructura

| Ruta | Contenido |
|---|---|
| `app/(drawer)/(tabs)/(stack)/` | home, products, profile, settings |
| `app/(drawer)/` | user, schedule |
| `components/shared/` | CustomButton, CustomDrawer |
| `store/` | Productos (datos) |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |
