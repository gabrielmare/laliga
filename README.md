# Football Analytics — FC Barcelona | StatsBomb Open Data

Análisis exploratorio de datos de fútbol usando datos event-by-event de StatsBomb Open Data.
Dos notebooks: análisis de eficiencia goleadora (xG) y visualizaciones tácticas sobre la cancha.

---

## Notebooks

### 1. Análisis xG vs Goles reales
Identifica qué jugadores del Barcelona fueron más clínicos y cuáles desperdiciaron
chances claras en base a su xG acumulado en la temporada.

![Top 10 jugadores por xG](./images/laliga_top10.png)
![xG vs Goles reales](./images/laliga_scatter.png)
![Diferencia Goles vs xG](./images/laliga_diff.png)

### 2. Visualizaciones tácticas — Pitch Maps
Shot map, heatmap de jugador y pass network usando `mplsoccer`.

![Shot Map](./images/shot_map.png)
![Heatmap](./images/heatmap.png)
![Pass Network](./images/pass_network.png)

---

## ¿Qué es el xG?

El **Expected Goals (xG)** mide la probabilidad de que un disparo termine en gol,
calculado en base a distancia al arco, ángulo, tipo de acción previa y parte del
cuerpo usada. Un jugador con Goles > xG supera las expectativas — es clínico.

---

## Sobre los datos

StatsBomb Open Data incluye cobertura event-by-event del FC Barcelona en varias
temporadas de LaLiga. Este análisis aprovecha esa cobertura para trabajar con el
dataset de mayor granularidad disponible de forma gratuita.

Para análisis de liga completa las opciones son:
- StatsBomb API (licencia comercial)
- Understat — xG agregados por jugador, gratuito
- Wyscout / Opta / InStat — datos profesionales

---

## Stack

- Python 3.14
- statsbombpy — acceso a StatsBomb Open Data
- mplsoccer — visualizaciones sobre la cancha
- pandas — manipulación de datos
- matplotlib / seaborn — visualización

## Cómo ejecutar

```bash
pip install uv
uv add statsbombpy mplsoccer pandas matplotlib seaborn
jupyter notebook
```

## Estructura del repo

```
├── notebooks/
│   ├── xg_laliga_1.ipynb       # análisis xG vs goles
│   └── pitch_maps_barca.ipynb  # shot map, heatmap, pass network
├── images/
│   ├── laliga_top10.png
│   ├── laliga_scatter.png
│   ├── laliga_diff.png
│   ├── shot_map.png
│   ├── heatmap.png
│   └── pass_network.png
└── README.md
```
