# Tonnetz

Red de notas interactiva e infinita para ver cómo se arman los acordes.

- **→** quinta justa · **↗** tercera mayor · **↘** tercera menor
- Cada triángulo hacia arriba es un acorde mayor y cada triángulo hacia abajo, uno menor. Dos triángulos vecinos comparten dos notas.

## Qué hace

- **Elegir un acorde y sumarle notas:** tocás un triángulo y queda fijada su tónica. Después sumás notas y el nombre se arma relativo a esa tónica (C → Cmaj7 → Cmaj9 → Cmaj13), con el grado de cada nota.
- **Notas sueltas:** sin tónica fijada, muestra la lectura más simple y todas las demás posibles.
- **Formas:** las notas vecinas se unen con líneas y las tríadas completas se rellenan. "Dibujar una forma" arma cualquier acorde o escala para comparar figuras (el °7 es una línea ↘, el aumentado una línea ↗).
- **Transformaciones P, L, R:** sobre una tríada, voltean el triángulo a un vecino que comparte dos notas (P: C↔Cm, R: C↔Am, L: C↔Em) y dejan dibujado el camino.
- **Tonalidad:** atenúa lo que queda fuera de la escala y numera los acordes (I, ii, iii, IV, V, vi).
- **Guitarra:** diapasón (afinación estándar, trastes 0–12) con las notas marcadas por grado.
- **Piano:** teclado con las notas tal como suenan al tocar el acorde.
- **Tus acordes:** armás una progresión con desplegables (grado → tipo con extensiones → bajo → compás nuevo o el mismo), en 4/4, 3/4, 6/8, 2/4 o 12/8. Se reproduce en la red con sonido, tempo, repetición y metrónomo, muestra el análisis de grados (I vi7 ii9 V13…) y se transpone cambiando la tonalidad. También importa un cifrado escrito (`| C | Am7 | Dm9 G13 |`).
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
| P, L, R | botones o teclas P, L, R | botones abajo del nombre |

## Instalar en el celular

Hace falta publicarla con GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). Después abrís la dirección en el celular y elegís "Agregar a pantalla de inicio" (Safari) o "Instalar app" (Chrome).

Es un sitio estático, sin dependencias ni proceso de build: `index.html`, `sw.js`, `manifest.webmanifest` e `icons/`.
