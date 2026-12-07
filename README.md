# Marvel Comics

Aplicación en React para explorar cómics de Marvel usando su API oficial. Se pueden ver los últimos cómics publicados, entrar en el detalle de cada uno y guardar los que te gustan en una lista de favoritos.

## Qué hace

- Listado de cómics ordenados por fecha de modificación.
- Página de detalle con portada, descripción y datos del cómic.
- Favoritos guardados en el `localStorage`, así que se mantienen al cerrar el navegador.
- Navegación entre páginas con React Router.

La API de Marvel pide firmar cada petición con un hash MD5 del timestamp y las claves pública y privada. Eso está en `src/marvelApi.js`.

## Tecnologías

- React 18
- React Router
- Axios
- crypto-js (para el hash MD5)

## Cómo arrancarlo

```bash
npm install
npm start
```

Hace falta tener claves de [Marvel Developer](https://developer.marvel.com/) y ponerlas en `src/marvelApi.js`.

Es un proyecto de 2024, así que puede que la API de Marvel ya no responda igual que entonces.
