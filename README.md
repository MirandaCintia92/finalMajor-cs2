# 🏆 FINAL DEL MAJOR — CS2.0

La final del Major de Counter-Strike 2 está por comenzar. Millones de espectadores siguen la transmisión mientras dos de los equipos más importantes del circuito competitivo se enfrentan en una serie profesional de alto nivel.

La plataforma necesita modelar el funcionamiento completo de una partida profesional para poder:

- analizar estadísticas avanzadas,
- registrar kills y MVPs,
- controlar economías,
- administrar skins,
- representar overtimes,
- y simular el comportamiento real de los jugadores durante una final internacional.

La partida enfrenta a:

- NAVI
- FaZe Clan

Cada equipo está compuesto por **5 jugadores**.

El ganador será el primer equipo en alcanzar **13 rondas**.

Sin embargo, si ambos equipos llegan empatados **12 a 12**:

- la partida entra automáticamente en overtime,
- se juegan 6 rondas adicionales,
- y gana el equipo que consiga más rondas durante el overtime.

Si el empate continúa:

- se inicia un nuevo overtime automáticamente.

---

# 👤 Los jugadores

De cada jugador se conoce:

- su nickname,
- el dinero disponible,
- kills,
- muertes,
- asistencias,
- MVPs,
- vida,
- armadura,
- el arma equipada,
- el inventario de skins que posee,
- y la cantidad de rondas sobrevividas.

Todos los jugadores comienzan la partida con:

- 800 dólares,
- 100 de vida,
- una pistola básica,
- 0 de armadura,
- y sin kills realizadas.

Durante las rondas los jugadores pueden:

- comprar armas,
- comprar skins,
- recibir daño,
- realizar headshots,
- eliminar enemigos,
- morir,
- plantar la bomba,
- o desactivarla.

Cuando un jugador elimina a otro:

- suma una kill,
- recibe dinero,
- y el jugador eliminado incrementa sus muertes.

Cuando un jugador recibe daño:

- disminuye su vida,
- la armadura puede absorber parte del impacto,
- y si su vida llega a 0 el jugador muere automáticamente.

---

# 🎮 Equipos de la final

## NAVI

- s1mple
- b1t
- jL
- Aleksib
- iM

## FaZe Clan

- karrigan
- ropz
- frozen
- rain
- broky

---

# ⚡ Jugadores especiales

Existen distintos tipos de jugadores.

## Jugadores agresivos

- reciben dinero extra cuando realizan headshots.

## Jugadores MVP

- obtienen MVPs al finalizar rondas con múltiples kills.

## Jugadores clutch

- reciben recompensas extra cuando ganan rondas en desventaja numérica.

---

# 🔫 Las armas

Las armas conocen:

- daño,
- precisión,
- costo,
- munición máxima,
- penetración de armadura,
- y la skin equipada.

## Estadísticas de armas

| Arma | Daño | Precisión | Costo | Munición |
|---|---|---|---|---|
| AK-47 | 36 | 75 | 2700 | 30 |
| M4A1-S | 33 | 90 | 2900 | 25 |
| AWP | 115 | 95 | 4750 | 10 |
| Desert Eagle | 53 | 60 | 700 | 7 |
| USP-S | 28 | 82 | 200 | 12 |
| Glock | 25 | 65 | 200 | 20 |
| MP9 | 26 | 70 | 1250 | 30 |
| P90 | 31 | 68 | 2350 | 50 |

## AK-47

- tiene mucho daño,
- mata instantáneamente con headshot,
- y posee gran penetración de armadura.

## M4A1-S

- posee gran precisión,
- menor retroceso,
- pero menor daño que la AK-47.

## AWP

- hace muchísimo daño,
- puede matar de un solo disparo,
- incluso atravesando parte de la armadura.

## Desert Eagle

- posee muchísimo daño,
- pero poca precisión.

Cuando un jugador compra un arma:

- pierde el dinero correspondiente,
- y pasa a equiparla automáticamente.

Cuando un jugador dispara:

- la munición del arma disminuye.

Si el cargador llega a 0:

- el arma necesita recargarse.

---

# 💰 Rondas económicas

También existen distintos tipos de rondas.

## Ronda eco

Los jugadores intentan gastar la menor cantidad de dinero posible.

## Force-buy

Los jugadores gastan prácticamente toda su economía para intentar ganar la ronda.

---

# 🎨 Las skins

Las armas pueden tener skins equipadas.

Cada skin conoce:

- nombre,
- rareza,
- precio,
- y cantidad de kills registradas.

## Skins legendarias

- aumentan el daño del arma un 15%.

## Skins épicas

- aumentan la precisión del arma en 10 puntos.

## Skins StatTrack

- registran automáticamente la cantidad de kills realizadas con esa arma.

Cada vez que un jugador elimina a otro utilizando una skin StatTrack:

- el contador de kills aumenta automáticamente.

---

# 💣 La bomba

La partida puede incluir el plantado de bomba.

La bomba conoce:

- si está plantada,
- la zona donde fue colocada,
- y el tiempo restante para explotar.

Cuando la bomba explota:

- Terrorist gana automáticamente la ronda.

Si un Counter-Terrorist logra desactivarla:

- la ronda pasa a ser para Counter-Terrorist.

También se desea representar:

- el plantado de bomba,
- la desactivación,
- y la explosión.

---

# 👥 Los equipos

Cada equipo conoce:

- sus jugadores,
- las rondas ganadas,
- el dinero total gastado,
- el lado actual,
- y el inventario total del equipo.

Un equipo puede pertenecer al lado:

- Terrorist
- Counter-Terrorist

Cuando un equipo gana una ronda:

- incrementa su cantidad de rondas ganadas.

Al finalizar la ronda 12:

- ambos equipos cambian de lado automáticamente.

Se desea conocer:

- qué equipo va ganando,
- qué equipo tiene más economía restante,
- qué equipo gastó más dinero,
- y cuál posee el inventario más caro.

---

# 🏆 La partida

La partida registra:

- los equipos participantes,
- el mapa actual,
- las rondas jugadas,
- el overtime actual,
- y los jugadores vivos.

La partida termina cuando:

- un equipo alcanza las 13 rondas,
- o gana un overtime.

Se desea conocer:

- si la partida terminó,
- qué equipo ganó,
- cuánto dinero total se gastó en armas y skins,
- si todos los jugadores tienen arma equipada,
- qué jugadores siguen vivos,
- qué jugador tiene más kills,
- qué jugador murió más veces,
- qué jugadores poseen KDA positivo,
- y qué arma realizó más kills durante la partida.

---

# 📝 Nota

Los valores necesarios que no estén definidos explícitamente pueden inventarse para las pruebas.

---

# ✅ Se pide

Modelar la solución utilizando:

- objetos y mensajes,
- polimorfismo,
- colecciones,
- y closures.

Inventar:

- una nueva arma,
- una nueva skin,
- y un nuevo tipo de jugador.

---

# ✅ Tests a realizar

Realizar tests verificando las siguientes situaciones:

- que `ropz` elimine a `jL` utilizando una AK-47 con headshot,
- que `ropz` reciba dinero extra por ser un jugador agresivo,
- que `s1mple` compre una AWP Dragon Lore y quede equipada automáticamente,
- que `Aleksib` no pueda comprar un arma si no posee dinero suficiente,
- que `b1t` consiga un MVP al finalizar una ronda con múltiples kills,
- que `broky` sobreviva una ronda completa sin recibir daño,
- que la skin StatTrack de `ropz` incremente su contador luego de una kill,
- que un disparo de AWP reduzca la vida de `iM` a 0,
- que la armadura de `rain` absorba parte del daño recibido,
- que una AK-47 con skin legendaria aumente correctamente su daño,
- que una skin épica aumente la precisión de una M4A1-S,
- que FaZe Clan gane una ronda mediante explosión de bomba,
- que NAVI gane una ronda luego de desactivar la bomba,
- que al finalizar la ronda 12 ambos equipos cambien de lado,
- que la partida entre automáticamente en overtime al llegar 12 a 12,
- que el overtime incremente correctamente la cantidad de rondas jugadas,
- que FaZe Clan gane el overtime y la partida finalice,
- que el sistema pueda determinar qué jugador tuvo más kills,
- que el sistema detecte qué jugador murió más veces,
- que el sistema determine qué equipo gastó más dinero en armas y skins,
- que el inventario de NAVI tenga mayor valor total que el de FaZe Clan,
- que el sistema identifique correctamente a todos los jugadores vivos luego de una ronda,
- que el sistema detecte cuál fue el arma más utilizada,
- y que la partida quede marcada como finalizada luego de existir un ganador.