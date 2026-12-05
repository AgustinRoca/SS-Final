# SS-Final: Propagación de incendios forestales

Trabajo final de Simulación de Sistemas (ITBA, primer cuatrimestre de 2021).

Simula la propagación de un incendio en un bosque de 100 x 100 celdas de 5 m, con una fracción de celdas ocupadas
por árboles y un árbol encendido en el centro. Cada árbol en llamas irradia calor (ley de Stefan-Boltzmann) a los
árboles sanos cercanos; la energía absorbida decae con la distancia según un coeficiente α que varía con la dirección
entre α_min y α_max, lo que deforma el frente de fuego en una elipse. Un árbol se enciende al llegar a la temperatura
de ignición y muere después del tiempo de quemado. Los experimentos varían α_max y la fracción de árboles y miden
temperatura promedio, árboles quemados y vivos, tamaño de la elipse y tiempo hasta la extinción.

Autores (según el historial de git): Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca)) y
[@gbarbieripederiva](https://github.com/gbarbieripederiva).

**Estado:** trabajo práctico terminado, no se mantiene. En 2026 se corrigieron el formato de los experimentos con
distintas proporciones de árboles (usaban `-` y los gráficos esperan `;`, así que `make graph_all_ratio` fallaba), el
largo de la elipse (solo se medía la mitad oeste) y los títulos de los gráficos de la elipse (se mide a los 500
minutos), así que los resultados no coinciden exactamente con los entregados en 2021.

## Requisitos

- JDK (probado con Temurin 17)
- GNU Make y bash
- Python 3.10 o superior para los gráficos (dependencias fijadas en `requirements.txt`)
- ffmpeg, para guardar la animación en `.avi`

## Compilar y correr

Los programas Java escriben en `./data`, así que se corren desde la raíz del repo. Los parámetros son constantes al
principio de cada clase.

```bash
make compile
make run_simulation   # una simulación -> data/output.txt
make run_all_alpha    # experimentos variando α_max -> data/experiment/alpha*.txt
make run_all_ratio    # experimentos variando la fracción de árboles -> data/experiment/ratio*.txt
make run_all          # todos los experimentos
```

También hay un target por experimento, por ejemplo `make run_varyingAlpha_TimeToExtinguish`.

## Gráficos

```bash
visualization/installMatplot.sh   # crea visualization/.env con las dependencias
make visualizer                   # anima data/output.txt y la guarda en visualization/animation/animation.avi
make graph_all_alpha
make graph_all_ratio
make graph_all
```

También hay un target por gráfico, por ejemplo `make graph_alpha_time_to_extinguish`.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `src/main/java/simulation` | Generador del bosque, simulación y programa principal |
| `src/main/java/simulation/models` | Celdas, árboles y posiciones |
| `src/main/java/simulation/experiment` | Experimentos variando α_max (`varyingAlpha`) y la fracción de árboles (`varyingTreeRatio`) |
| `visualization` | Animación en matplotlib |
| `visualization/graph` | Gráficos de los experimentos |

## Licencia

[MIT](LICENSE)
