# Tonnetz

Red de notas interactiva e infinita para ver cómo se arman los acordes.

- **→** quinta justa · **↗** tercera mayor · **↘** tercera menor
- Cada triángulo hacia arriba es un acorde mayor y cada triángulo hacia abajo, uno menor. Dos triángulos vecinos comparten dos notas.

## Qué hace

- **Elegir un acorde y sumarle notas:** tocás un triángulo y queda fijada su tónica. Después sumás notas y el nombre se arma relativo a esa tónica (C → Cmaj7 → Cmaj9 → Cmaj13), con el grado de cada nota.
- **Notas sueltas:** sin tónica fijada, muestra la lectura más simple y todas las demás posibles.
- **Formas:** las notas vecinas se unen con líneas y las tríadas completas se rellenan. "Dibujar una forma" arma cualquier acorde o escala para comparar figuras (el °7 es una línea ↘, el aumentado una línea ↗).
- **Sonido:** botón ▶ para escuchar el acorde.
- Funciona sin conexión y se puede instalar como app (PWA).

## Uso

| Acción | Computadora | Celular |
|---|---|---|
| Moverse | arrastrar | arrastrar |
| Zoom | rueda | pellizcar |
| Sumar o quitar nota | clic | tocar |
| Elegir acorde | clic en un triángulo | tocar un triángulo |
| Fijar tónica | clic derecho en una nota | mantener apretada una nota |

## Instalar en el celular

Hace falta publicarla con GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). Después abrís la dirección en el celular y elegís "Agregar a pantalla de inicio" (Safari) o "Instalar app" (Chrome).

Es un sitio estático, sin dependencias ni proceso de build: `index.html`, `sw.js`, `manifest.webmanifest` e `icons/`.
