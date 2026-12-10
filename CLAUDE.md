# Age of Navies

Juego web de barcos de la era de la vela (1400–1700). Se juega en https://ageofnavies.com.
Lo hacen dos socios, cada uno con su Claude. Este archivo y `docs/BITACORA.md` son el contexto compartido: lo que no esté acá o en el código, el otro Claude no lo sabe.

## Antes de tocar nada

1. `git pull --rebase origin main` — el otro socio puede haber subido cambios.
2. Leer las últimas entradas de `docs/BITACORA.md`.
3. Una sola vez por compu: `git config core.hooksPath .githooks` (sella la versión sola en cada commit).
4. **Comprobar que gstack está instalado. Sin gstack no se trabaja en este repo** (ver "gstack es obligatorio" más abajo).

## Regla para el Claude de cada socio: mantener estos .md al día

Vale para los dos Claudes, en **cada cambio**, sin que el socio lo pida:

- Agregar la entrada del cambio arriba de todo en `docs/BITACORA.md` (qué cambió, por qué, qué quedó pendiente, qué hay que republicar).
- Actualizar este `CLAUDE.md` si cambió algo de lo que dice: un archivo nuevo en la tabla, una regla del juego decidida, un paso para probar o publicar, un pendiente que se resolvió o apareció.
- Commitear los `.md` **en el mismo commit** que el código, así nunca quedan atrasados.
- Si algo de este archivo ya no es cierto, corregirlo en el momento; no dejarlo para después.

Lo que no quede escrito acá, el Claude del otro socio no lo sabe.

## gstack es obligatorio

Este proyecto se trabaja con [gstack](https://github.com/garrytan/gstack), el paquete de skills y subagentes para Claude Code. Los dos socios trabajan igual, con las mismas herramientas.

**Instrucción para Claude, al empezar cada sesión:** fijate si tenés disponibles los skills de gstack (`/review`, `/qa`, `/investigate`, `/plan-ceo-review`). **Si no están, no hagas nada en este repo:** no edites archivos, no commitees, no publiques. Decile al socio que falta gstack, instalalo con el comando de abajo (necesita Git, [Bun](https://bun.sh/) y Node.js) y recién después seguí.

```bash
git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup --team
```

El repo trae un control (`.claude/settings.json` y `.claude/hooks/check-gstack.cjs`, el "modo equipo" de gstack) que bloquea el uso de skills si gstack no está instalado; necesita Node.js y Claude Code actualizado. El control frena los skills, no la edición de archivos: lo de no tocar nada sin gstack lo cumple Claude siguiendo esta regla.

Se clona en la compu de cada socio (`~/.claude/skills/gstack`), no adentro de este repo. Si después de instalarlo los skills siguen sin aparecer, reiniciar Claude Code.

**Cómo se usa en cada cambio** (no es opcional):

| Momento | Skill |
|---|---|
| Proponer una mejora o decidir qué hacer | `/plan-ceo-review` (y `/plan-eng-review` si el cambio es grande) |
| Un bug que no se entiende | `/investigate`, antes de tocar código |
| Probar el cambio en el navegador (localhost) | `/qa` |
| Antes de commitear | `/review` sobre el diff |
| Cambios de login, base de datos o servidor | `/cso` |
| Cambios visuales | `/design-review` |

Lo que encuentren `/qa` y `/review` se arregla antes de mostrarle el cambio al socio. `/ship` y `/land-and-deploy` no reemplazan las reglas de este archivo: acá se publica solo con el OK del socio y con los pasos de "Publicar".

## Cómo se trabaja

- **Idioma:** se trabaja en español rioplatense: commits, comentarios del código y los textos del juego tal como se escriben en el código (después se traducen a 8 idiomas, ver "Idiomas y pantalla clara").
- **Roles de Claude:** dev (implementa y prueba), QA (busca bugs y los verifica en el navegador) y CEO (propone mejoras con datos reales, sin inventar números).
- **Flujo:** cada cambio se prueba primero en localhost y se muestra al socio. **No se sube nada sin su OK explícito.**
- **Al terminar un cambio:** actualizar `docs/BITACORA.md` y este archivo, como dice la regla de arriba.
- **Ramas:** si trabajaste en una rama, apenas sus cambios estén en `main` **borrala**, en GitHub y en tu compu (`git push origin --delete <rama>` y `git branch -d <rama>`). Antes comprobá que no le quede nada sin unir (`git log origin/main..origin/<rama>` tiene que salir vacío). En el repo solo quedan `main` y las ramas con trabajo en curso (pedido de Nicolás, 12/11/2026).
- **Antes de commitear:** correr `node scripts/probar-sim.mjs` y `node scripts/probar-textos.mjs`. Si se tocó el Kraken (o la simulación que usa: balas, hundir, abordaje, la foto del servidor), también `node scripts/probar-kraken.mjs` y `node scripts/probar-kraken-red.mjs`. Si se tocó la práctica guiada o algo que usa (disparos, abordaje, cofres, puerto), también `node scripts/probar-practica.mjs`.
- **Commits:** en español, describiendo el cambio para un jugador, con la línea `Co-Authored-By` de Claude.
- **Originalidad:** es un juego propio. Sirven de referencia de género otros juegos de barcos y de estrategia, pero no se copian nombres, arte, unidades ni bonificaciones de ningún juego existente. Las civilizaciones, banderas y mapas salen de la historia real.

## Probar en la compu

```bash
python -m http.server 5180
```

Abrir http://localhost:5180. No hay paso de build: es HTML, CSS y módulos de JavaScript sin dependencias.

## Publicar

1. Commit (el hook corre `node scripts/version.mjs` y sella `?v=` en `index.html`; si no está el hook, correrlo a mano antes del commit).
2. `git push origin main`.
3. GitHub Pages publica solo y una acción de GitHub vacía la caché de Cloudflare (tarda cerca de un minuto).
4. Si cambió algo de `servidor/` o de la simulación (`src/juego.js`, `src/puerto.js`, `src/mundo.js`, `src/barcos.js`, `src/config.js`, `src/mapas.js`), republicar también el servidor del mar (ver "Juego en línea"). Si no, el sitio y el servidor quedan con reglas distintas.

El sello de versión existe porque una vez el sitio quedó roto por mezclar archivos viejos (en caché) con nuevos. No sacarlo.

## Dónde está cada cosa

| Archivo | Qué tiene |
|---|---|
| `index.html`, `estilos.css` | Pantallas (diseño de flota, puerto, perfil, menú de mapas) e indicadores |
| `src/config.js` | Todo el balance: civilizaciones, cascos, velas, munición, tripulación, precios del puerto, enemigos, viento |
| `src/mapas.js` | Los 20 mapas históricos: clima, costas y reglas de cada uno |
| `src/mundo.js` | Genera el mundo de una partida a partir del mapa (con semilla: el mismo mapa sale siempre igual) |
| `src/barcos.js` | Estadísticas de un barco según su diseño |
| `src/juego.js` | La simulación: movimiento, viento y ráfagas, cañones, bots, gancho de abordaje, flota (junta el oro a la vista; le tira a los tritones y al Kraken; si queda a más de 2500 de su jefe o se traba aparece a su lado, `REAGRUPE_FLOTA`), un barco que no avanza se detecta por su recorrido real y sale hacia el agua más libre (`bloqueado`, `rumboLibre`), remolinos (nunca tiran más que el 60 % de lo que anda el barco a toda vela: siempre se puede salir), tritones (nadan bordeando la costa, nunca cruzan tierra; solo mueren si les pegás), flota del tesoro y el Kraken (`actualizarKraken`: las monedas del tesoro maldito, sus ocho ataques en `lanzarAtaque` / `actualizarAtaquesKraken`, la furia y la deuda saldada; sus números en `KRAKEN` de `config.js`) |
| `src/dibujo.js` | Todo lo que se pinta en el canvas; los barcos se guardan como imagen para que sea fluido |
| `src/escenarios.js` | La identidad visual del mar: paleta y escenarios (atardecer, mañana, noche, tormenta, eclipse, kraken) como números, el escenario elegido en el inicio de la app (`aon-inicio`) y las preferencias de dibujo (`aon-graficos`). Solo dibujo |
| `src/terreno.js` | La tierra con relieve (arena, vegetación, bosque, roca, nieve, hielo), pintada por baldosas una sola vez con la luz del escenario. Solo dibujo; apagada (`terreno: 0`) queda la tierra lisa |
| `src/terreno-obrero.js` | Hilos aparte (Web Workers) que arman las baldosas del relieve para no frenar el dibujo; hasta 4, compartidos por todas las partidas. Si el navegador no deja crear hilos, `terreno.js` las arma en el hilo principal de a poco |
| `src/arte-real.js` | Acabado realista común de los barcos (velas, cubierta, casco, cañones, sombra del aparejo). Lo llaman todos los `arte-*.js`; no cambia diseños. `src/arte-realista.js`: el galeón español entero en ese estilo |
| `src/controles.js` | Las teclas configurables (Ajustes → Controles): acción → tecla, guardadas en `aon-teclas`. `main.js` pregunta `accionDe(tecla)` en vez de comparar letras |
| `src/luces.js` | Los faroles de cada barco como datos (por civilización y casco). Los dibuja `dibujarLuces` en `dibujo.js`, junto con el destello de los cañonazos |
| `src/agua.js` | El agua: un lienzo WebGL (`#agua`) debajo del lienzo del juego, en una sola pasada (oleaje, profundidad, destellos, cáusticas, espuma). Sin WebGL, `dibujo.js` pinta el mar liso |
| `src/kraken-dibujo.js` | El dibujo del Kraken (tentáculos con ventosas, percebes, dos ojos que siguen a los barcos), la zona marcada, el golpe, los otros ataques (barrido, chorro, agarre, tinta, remolino, mirada), la furia, la muerte, la noche con tormenta y la moneda maldita que vuela al barco. Solo dibuja: lo que pasa lo decide `juego.js` o el servidor |
| `scripts/probar-kraken.mjs` | Prueba del Kraken: marcas, zona (centro, borde, afuera, esquivar), cañonazos, furia, muerte con su oro, que se vaya. `probar-kraken-red.mjs`: lo mismo en línea, servidor contra cliente |
| `src/arte-britanico.js`, `src/arte-vikingo.js`, `src/arte-espanol.js`, `src/arte-portugues.js`, `src/arte-frances.js` | Arte propio de los barcos de esas cinco civilizaciones (un diseño por casco y 4 estados de daño). `dibujo.js` los usa a través del mapa `ARTE`; sumar otra civilización = un archivo nuevo y una línea ahí |
| `src/arte-motor.js`, `src/arte-emblemas*.js` | Motor de arte por piezas (cascos, velas cuadras, latinas, de junco y cangrejas, castillos, casetas, remos…) y las tallas y emblemas. Mismo estilo que los cinco de arriba, con los cuatro estados de daño |
| `src/arte-sueco.js`, `arte-holandes.js`, `arte-aleman.js`, `arte-otomano.js`, `arte-chino.js`, `arte-japones.js` | Varias propuestas de barco por casco para cada una de esas seis civilizaciones |
| `src/arte-elegidos.js` | Cuál de esas propuestas usa el juego en cada casco (elección de Cristian). Para cambiar un barco se cambia el nombre acá |
| `propuestas/` | Galería para ver y comparar las propuestas (`/propuestas/`). No es parte del juego: usa los mismos archivos de `src/` |
| `src/banderas.js` | Banderas históricas de cada civilización |
| `src/cuenta.js` | Login con Google, nombre de jugador y estadísticas (Supabase) |
| `src/idioma.js`, `src/textos.js`, `src/textos-historia.js` | Idiomas: la función `t()` y las traducciones (una fila por texto, una columna por idioma) |
| `src/puerto.js` | Qué se compra en el puerto y qué hace cada compra (lo usan la pantalla y el servidor) |
| `src/red.js` | Juego en línea: se conecta al mar compartido y arma una partida con lo que manda el servidor |
| `sonido/` | Las pocas grabaciones que se usan (hoy, el estampido del cañón), con su origen y licencia en `sonido/LEEME.md` |
| `src/practica.js` | Práctica guiada (11 pasos en un mar sin enemigos: qué pide cada uno, qué teclas se pintan y cuándo se da por hecho) y la guía del juego (8 láminas). La pantalla la arma `main.js`; el círculo que marca a dónde ir es `j.marca` en `dibujo.js`. Prueba: `node scripts/probar-practica.mjs` |
| `src/sonido.js` | Música del lobby, mar, viento y cañones. Casi todo se genera con Web Audio; el estampido del cañón es una grabación (`sonido/canon.mp3`). Dos volúmenes aparte (efectos y música) que se cambian en Ajustes y se guardan en el navegador. Los cañonazos llegan por `partida.alEfecto` (lo llama `efecto()` de `juego.js`, el mismo evento que dibuja el humo). `window.flota.sonido.probar()` mide cada sonido sin parlantes |
| `servidor/` | Servidor del mar compartido (Cloudflare Workers + Durable Object). Corre la misma `juego.js` |
| `src/main.js` | Une todo: pantallas, controles y el ciclo del juego |
| `supabase/migrations/` | Tablas y funciones de la base |
| `scripts/probar-reentrar.mjs` | Prueba, sin red, que un capitán hundido puede volver a entrar (reaparecer) |
| `scripts/probar-reaparecer.mjs` | Reaparecer en línea de punta a punta, sin red: `src/red.js` contra `servidor/worker.js`, con la foto vieja que llega después de pedirlo |
| `scripts/` | `version.mjs` (sello de versión), `publicar.mjs` (publicación manual de respaldo) y las pruebas `probar-sim`, `probar-red` y `probar-textos` |

La simulación (`juego.js`) no toca la pantalla ni el teclado: recibe una entrada y avanza un paso. Mantenerlo así, porque el mismo archivo corre en el navegador (modo solo) y en el servidor (juego en línea).

## Idiomas y pantalla clara

- El juego está en 8 idiomas (ES, EN, PT, FR, PL, IT, DE, TR). En el código los textos se escriben **en español** y se muestran con `t('texto')`; los huecos van `{así}` y los datos aparte: `t('{n} oro', { n: 50 })`.
- Cada texto nuevo necesita su fila en `src/textos.js` (o `src/textos-historia.js` si es de civilizaciones o mapas) con las 7 traducciones. `node scripts/probar-textos.mjs` avisa si falta alguna.
- Los textos fijos de `index.html` llevan el atributo `data-t`.
- La simulación no traduce: manda el texto en español y los datos (`aviso(cap, 'Perdiste tu {barco}', 'malo', { barco })`) y la pantalla lo traduce. Así en línea cada jugador lo ve en su idioma.
- Los colores están en variables al principio de `estilos.css`; la pantalla clara (`data-tema="claro"`) las redefine. No escribir colores fijos en reglas nuevas.

## Juego en línea

- Hay un mar compartido para todos, estilo agar.io, con el mapa que cambia una vez por día, y además **salas**: mares aparte para jugar con amigos o con desconocidos. El modo solo sigue aparte, con el mapa que se elija.
- **Fotos parciales (16/11/2026):** el servidor manda en cada paso (20 por segundo) solo los barcos a la vista de cada jugador (`VISTA`: 3000 × 2000 alrededor de su barco, más su flota) y el mar entero uno de cada `TODO_CADA` (8) pasos, con `p: 1` en las parciales. El navegador avisa que las entiende con `cv: 2` en `entrar`; uno anterior recibe siempre el mar entero. En las parciales, los barcos que no vinieron siguen donde estaban (`foto` en `src/red.js`). Lo común de cada foto se pasa a texto una sola vez por paso. Con 24 jugadores y su flota repartidos por el mar: unos 100 KB/s por jugador (antes ~200) y 3–6 ms por paso de 50. Se mide con `node scripts/probar-carga.mjs . 24 6` (`REPARTIR=1` los reparte).
- **Defensas del servidor:** cada conexión tiene un cupo de 40 mensajes por segundo (80 de golpe), mensajes de hasta 4 KB, 400 faltas y se corta (código 1008); `entrar` una vez cada 1,5 s; hasta 4 conexiones por IP y hasta los lugares del mar más 12 (`LIMITE` en `servidor/worker.js`). La lista de salas públicas solo se lee desde afuera (POST da 405): los avisos de cada sala llegan por adentro, entre objetos del servidor.
- **Tabla de mejores saqueos:** la informa el navegador (`registrar_progreso`), así que no se puede blindar del todo. Topes (`supabase/migrations/20261116000000_topes_saqueo.sql`): cupo de oro por cuenta que arranca en 0 y se recarga a 250 por segundo de reloj (hasta 150.000), el mejor saqueo de una partida no pasa del oro que esa partida informó y el tiempo jugado no pasa del tiempo real. La solución de fondo sería que el servidor del mar informe el oro de las partidas en línea.
- **Salas** ("Jugar con amigos"). Quien crea la sala elige el mapa, cuántos jugadores (2 a 12), si es pública y las reglas (viento sí o no, abordajes sí o no). Cada sala tiene un código de 5 letras: se entra escribiéndolo, con el enlace `https://ageofnavies.com/?sala=CODIGO` o desde la lista de salas públicas. La sala existe mientras tenga gente; vacía, desaparece. En el servidor cada sala es otro Durable Object de la misma clase (`sala-CODIGO`; el mar de todos es `mar-1`), y uno más (`salas`) lleva en memoria la lista de públicas: cada sala pública le avisa cuánta gente tiene al entrar o salir alguien y cada 20 segundos, y a los 70 segundos sin avisos sale de la lista. Todavía no hay lista de amigos: se invita pasando el código. Las invitaciones a amigos de Steam llegan con la integración de Steam (app de escritorio).
- **Viento:** un rumbo general que se curva según la zona (`vientoEn(j, x, y)`), ráfagas que viajan con él (la mancha que se mueve) y, cada 150 a 240 segundos, un cambio de rumbo anunciado. Las rachas (círculo con flechitas cerca de cada capitán) se sacaron el 13/11/2026 por pedido de Nicolás: no volver a ponerlas sin hablarlo.
- **Flota capturada:** orden (seguirme o atacar, **Q**) y formación (**W**: a tu lado, en línea, en cuña, en frente), también como botones en el panel. G y H siguen andando. Cuando no pelea, la flota va sola a juntar los cofres que flotan a la vista (650 del barco del jugador) y vuelve a su lugar.
- **Teclas** (decididas por Nicolás el 13/11/2026): Q y W son de la flota; el disparo por teclado es A (babor) y D (estribor), además del ratón y la barra; las velas, flechas o rueda. No volver a poner el disparo en Q/E ni las velas en W/S.
- **Reglas de la partida** (`j.reglas` en `src/juego.js`): `viento` y `abordajes`, las dos encendidas por defecto. Se eligen en el astillero (valen para el modo solo y para la sala que uno crea). Sin viento, `j.viento` es `null` y el servidor no manda `vi`; el navegador distingue eso de un servidor viejo porque el nuevo dice `v: 2` al entrar.
- El servidor (`servidor/worker.js`, en `mar.ageofnavies.com`) corre `src/juego.js` con varios capitanes y manda una foto del mar 20 veces por segundo. Decide posiciones, daño y oro; el navegador solo manda a dónde apunta y qué dispara.
- `juego.js` maneja varios capitanes (`j.capitanes`); el modo solo es el caso de uno. No meterle nada de pantalla ni de teclado.
- El puerto es zona segura: ahí no se puede disparar ni recibir daño.
- Versiones cruzadas: el servidor nuevo dice `v: 2` al entrar (mundo sin callejones); si no lo dice, el navegador arma el mundo viejo para que las islas coincidan. El navegador manda las velas elegidas (`v`) y el servidor manda el viento (`vi`) en cada foto. Si el servidor es anterior al viento, el juego no dibuja viento y le traduce las velas a distancia del cursor; si el navegador es anterior, el servidor saca las velas de la distancia como antes. Así ninguno de los dos se rompe mientras el otro no se actualizó.
- En la pantalla de inicio hay tres botones: "Jugar online" (el mar de todos), "Jugar con amigos" (salas) y jugar solo contra bots eligiendo el mapa.
- Publicar el servidor: `cd servidor && npx wrangler deploy` (necesita `npx wrangler login` una vez). El servidor está en la cuenta de Cloudflare de Nicolás: hasta que el otro socio tenga acceso a esa cuenta, la republicación la hace él (avisarle en la bitácora con "hay que republicar el servidor").
- Probar sin navegador: `node scripts/probar-sim.mjs` (simulación) y `node scripts/probar-red.mjs` (servidor, con `npx wrangler dev` corriendo en `servidor/`). Para que el juego en la compu use ese servidor de prueba: `http://localhost:5180/?mar=local`. Sin `?mar=local`, localhost se conecta al servidor publicado.
- Después de publicar el servidor: `node scripts/probar-red.mjs wss://mar.ageofnavies.com/mar` y mirar `https://mar.ageofnavies.com/estado`.

## Reglas del juego que ya se decidieron

- El barco pone la proa hacia el cursor, esté cerca o lejos. Las velas se eligen con las flechas ↑ / ↓ o la rueda (de aferradas a todo el trapo); menos vela = recarga más rápida.
- Clic izquierdo dispara babor (el costado izquierdo del barco, no de la pantalla), clic derecho estribor, espacio los dos. Q y E siguen andando.
- **El viento es la mecánica central.** Sopla en una dirección que rota despacio; de popa o de aleta el barco anda más, ciñendo menos y de proa a menos de la mitad, pero nunca queda frenado. Las ráfagas (manchas que cruzan el mapa, se ven en el agua y en el minimapa) dan un 30 % extra con el viento a favor. Las latinas ciñen mejor y las cuadras rinden más de popa. Los bots sienten el mismo viento. Los números están en `VIENTO`, en `src/config.js`.
- Se pelea de costado. **Abordaje:** con F el gancho sale volando recto hacia el cursor (hay que apuntarle al casco) y llega a 210 de distancia; antes de la pelea por tripulación llegaba a 250 y se podía tirar de muy lejos. Si engancha, empieza una pelea de varios segundos: las dos tripulaciones pierden gente según su fuerza, se ven las sogas y una barra con las dos tripulaciones, ese costado no dispara y cualquiera corta las sogas con F. La versión de "arrimarse, igualar la velocidad y apretar F" se descartó por tosca (Nicolás, 12/11/2026): no pedir de nuevo igualar la velocidad. Números en `ABORDAJE` (`src/juego.js`).
- El oro saqueado está en riesgo hasta entrar al puerto. Los barcos capturados navegan en formación (con el jefe parado no se mueven aunque gire, nunca forman sobre una isla, no se lastiman contra la costa y no le tiran al barco que estás abordando); con G atacan.
- Cada civilización es un equipo: tus barcos y los de tu civilización (bots y otros jugadores) no se dañan ni se abordan; bots de civilizaciones distintas se pelean entre ellos. El galeón del tesoro y sus guardias son un equipo aparte, enemigo de todos los capitanes.
- Cada barco lleva la bandera entera de su civilización en el asta de popa (no en el medio). Amigo o enemigo lo marca el color de la barra de vida.
- Zoom de cámara con Ctrl + rueda (la rueda sola maneja las velas).
- Además de las ráfagas grandes hay **rachas**: soplos de unos 6 segundos que aparecen cerca de cada capitán, en cualquier dirección. Tomadas con la proa hacia donde soplan empujan fuerte aunque el viento general esté en contra.
- Cada capitán elige **una habilidad** en el astillero y la usa con R (andanada doble, ancla de combate, carpinteros, remos y trapo). Están en `HABILIDADES`, en `src/config.js`; los bots no las usan.
- Los mercantes se ven siempre en el minimapa (rombo dorado) y son la forma fácil de hacer oro.
- **Tierras de un solo cuerpo:** las tierras grandes son círculos; `crearMundo` rellena el tramo entre dos vecinas cuando se tocan o cuando dejan un paso de menos de 280, para que no queden rincones ni pasos angostos donde se traban los barcos (pedido de Nicolás, 12/11/2026). Un paso angosto se deja abierto solo si cerrarlo deja una parte del mar sin salida. El servidor dice `v: 5` al entrar (`v: 4`: mar de 6400; `v: 3` unía solo las que se tocaban); el navegador arma el mundo según ese número.
- **Tamaño del mar:** 7000 × 7000 (`MUNDO` en `src/config.js`; era 6400 hasta el 15/11/2026, pedido de Nicolás para cuando haya muchos jugadores). Las costas de `mapas.js` están dibujadas sobre 6400 (`MUNDO.base`) y `crearMundo` las escala; las islas sueltas, escollos, icebergs y remolinos se suman en proporción a la superficie (misma densidad). La cantidad de bots no cambió.
- **`j.jugador` nunca puede ser `null` con la partida empezada**, y `cuadro()` (`src/main.js`) pide el próximo cuadro al empezar: si se rompe cualquiera de las dos cosas, un error en un cuadro congela el juego (pasó con "Volver al mar" en línea, 12/11/2026).
- **Pantalla de carga:** `index.html` arranca con `<html class="cargando">` (solo el logo); `main.js` saca la clase al final, cuando ya pintó todo.
- **Si te hunden, reaparecés:** a los 6 segundos (o tocando "Volver al mar") volvés al puerto con el mismo barco que habías armado, desde cero: sin el oro, las mejoras ni la flota de antes. En línea es el mismo mar o la misma sala (el navegador manda `entrar` de nuevo por la misma conexión). Para armar otra flota u otra civilización: "Cambiar de flota" en esa pantalla, o ESC dos veces seguidas durante la partida.
- El mundo se arma sin callejones: se sacan los islotes que dejan un paso de menos de 280 con otra tierra. Un bot que queda trabado sale solo hacia mar abierto.
- El galeón del tesoro es un evento: uno solo cada tanto, rumbo al puerto, con cuatro guardias (dos corsarios y dos balandros, sin mejoras). No recibe daño hasta hundir a los guardias y **no se aborda nunca**: hay que hundirlo (Cristian, 13/11/2026). Los guardias no se alejan del galeón para perseguir a nadie y, cuando el galeón cae, lo capturan o llega al puerto, se van.
- En el puerto se puede reforzar el casco (+45 por nivel, hasta 6) y comprar un casco más grande (nunca más chico), además de cañones, munición y velas: con oro suficiente se llega al mejor galeón.
- Un barco dañado va más lento. Parado junto a una isla se repara hasta el 75 %.
- A los bots el casco castigado también les baja la tripulación (`BAJAS_CASCO`); a los jugadores solo les baja con la baja al azar de cada bala, como siempre.
- Los tritones solo mueren a cañonazos (no hay mosquetes automáticos: se sacaron el 15/11/2026 porque los jugadores veían "abatido" sin disparar). Tu flota les tira con sus cañones, y también al Kraken: en formación, de pasada cuando se les ofrece el costado; al ataque, yendo a buscarlos (`bichoCercano`, `fuegoOportunista` e `iaEscolta` en `src/juego.js`). Los disparos de la flota son cañonazos reales, se ven.
- Los remolinos son solo remolinos (sin monstruo). El Kraken es aparte: lo despierta quien junta 3 **monedas del tesoro maldito de Flint Braun** (una por galeón del tesoro hundido; se ven en la tabla a la derecha del puntaje). Tiene ocho ataques que elige al azar (zona, lluvia de zonas, barrido, chorro, agarre, tinta, mirada fija, buceo con remolino). Si hunde al que lo despertó, la deuda queda saldada y se va (Cristian, 13/11/2026).
- Mapas y civilizaciones son de 1400 a 1700, con banderas de época (no las modernas).

## Servicios

- **Hosting:** GitHub Pages desde `main`, detrás de Cloudflare (proxy, SSL estricto, Web Analytics).
- **Base de datos:** Supabase, proyecto `age-of-navies`. La clave que aparece en `src/cuenta.js` es la pública y está bien que esté en el código. Las claves privadas nunca van al repo.
- **Login:** Google, configurado en Supabase.
- El repo es público: no escribir acá mails, claves ni datos personales.

## Pendientes conocidos

- En línea: mostrar la soga del gancho de otros jugadores; lista de amigos e invitaciones (hoy se pasa el código de la sala); que una sala guarde quién la creó para poder echar gente.
- Habilidades especiales (por ejemplo, el ancla para girar en el lugar).
- Controles para celular.
- Sonido: reemplazar la música generada por una grabada si se consigue una con licencia; sonido propio para el abordaje, la reparación y el oro.
- Revisión de las traducciones por hablantes nativos; botón de ajustes durante la partida.
