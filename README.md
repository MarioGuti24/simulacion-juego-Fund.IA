# 🏙️ Red Urbana

> Simulación estratégica de desarrollo urbano basada en decisiones probabilísticas.

Red Urbana es un juego de estrategia por turnos para dos jugadores desarrollado en Python.
Cada jugador actúa como planificador urbano y compite por construir la ciudad más eficiente
sobre un tablero compartido de 14×14 casillas, tomando decisiones condicionadas al resultado
de un dado.

Proyecto desarrollado para la asignatura **Fundamentos de Inteligencia Artificial**
— Grado en Ingeniería Matemática, Universidad CEU San Pablo.

---

## 📋 Requisitos

- Python 3.8 o superior
- No requiere librerías externas

---

## ▶️ Cómo ejecutar

```bash
python juego_ciudad.py
```

Al iniciar, el programa solicitará:

| Parámetro | Descripción |
|---|---|
| Nombre de los jugadores | Identificador que aparecerá durante la partida |
| Modo de juego | `humano` (introduces coordenadas) o `auto` (el sistema juega solo) |
| Semilla aleatoria | Opcional — permite repetir una partida con las mismas tiradas |
| Mostrar tablero | Si deseas ver el estado del tablero tras cada turno |

---

## 🎮 Cómo se juega

### Objetivo
Obtener la mayor puntuación posible construyendo elementos urbanos sobre el tablero.
Gana el jugador con más puntos al finalizar los 25 turnos de cada uno.

### Estado inicial
- Tablero de **14×14 casillas** vacías.
- El **Jugador 1** comienza con su ayuntamiento en la esquina superior izquierda `(1,1)`.
- El **Jugador 2** comienza con su ayuntamiento en la esquina inferior derecha `(14,14)`.
- Quién es J1 se decide mediante una tirada de dado inicial; gana el número más alto.

### Turno
En cada turno el jugador activo lanza un dado de seis caras. El resultado determina
qué acción puede realizar:

| Dado | Acción principal | Acción alternativa |
|:---:|---|---|
| 1 | Construir un camino | — |
| 2 | Construir dos caminos | — |
| 3 | Construir una casa | Construir un camino |
| 4 | Construir un parque | Construir un camino |
| 5 | Construir una urbanización | Construir dos caminos |
| 6 | Bombardear una construcción rival | Construir dos caminos |

La acción alternativa solo se aplica si la principal no es posible en ese turno.

---

## 🏗️ Tipos de construcciones

### Camino
- Ocupa **1 casilla**.
- Debe estar conectado a la red propia (caminos existentes o ayuntamiento).
- No otorga puntos, pero es imprescindible para expandirse.

### Casa 🏠
- Ocupa **1 casilla**.
- Debe estar adyacente a un camino propio.
- No puede haber otra casa ni urbanización en las **8 casillas que la rodean** (zona de exclusión 3×3).
- Vale **2 puntos**.

### Parque 🌳
- Ocupa **1 casilla**.
- Debe estar adyacente a un camino, casa o urbanización propia.
- Vale **1 punto**.

### Urbanización 🏢
- Ocupa **4 casillas** formando un bloque de **2×2**.
- Las cuatro casillas deben estar libres.
- Al menos una casilla del bloque debe ser adyacente a un camino propio.
- Zona de exclusión de **4×4**: no puede haber casas ni urbanizaciones en ese perímetro.
- Vale **4 puntos**.

---

## 💣 Evento especial: bombardeo (dado = 6)

Permite destruir una construcción del rival (casa, parque o urbanización).
El ayuntamiento **no puede ser destruido**. Tras el bombardeo, las casillas quedan libres.

---

## 🏆 Puntuación y victoria

| Construcción | Puntos |
|---|:---:|
| Casa | 2 |
| Parque | 1 |
| Urbanización | 4 |

La partida termina cuando ambos jugadores han completado sus **25 turnos**.
Gana quien tenga más puntos. En caso de empate, la partida se declara igualada.

---


## 👥 Autores

**Fernando Violero · Hugo Fernández · Mario Gutiérrez**  
Grado en Ingeniería Matemática — Universidad CEU San Pablo
