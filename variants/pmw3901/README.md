# Varianta: pmw3901

<p align="center">
  <img src="assets/optical-flow-module.png" alt="PMW3901 module" width="280"/>
</p>

## Parametry

| Parametr | Hodnota |
| --- | --- |
| Senzor | PMW3901 |
| Rozhraní | SPI |
| Konektor | JST-PH 6-pin |
| Rozměry | ~38 × 25 × 30 mm |
| Hmotnost | ~22 g |
| Materiál | PLA |

<p align="center">
  <img src="assets/flow-sensor-module-explode.png" alt="Exploded" width="360"/>
</p>

## Kusovník

| Položka | Množství | Poznámka |
| --- | --- | --- |
| Tělo / víko / držák konektoru (tisk) | 1 sada | |
| PMW3901 (breakout) | 1 | |
| JST-PH 6-pin | 1 | |
| Kabeláž | 1 | |
| Spoje M4 | dle návrhu | |

Historicky: Module-Flow v `rmodus-bom.xlsx` ([doc-thesis](https://github.com/R-MODUS/doc-thesis)).

## Montáž

1. Osaz PMW3901 do těla, zajisti držák konektoru.
2. Vyveď JST-PH 6-pin (SPI + napájení).
3. Namontuj optikou k podlaze; nastav výšku.
4. Ověř komunikaci SPI ve svém firmware / ROS driveru.

Další fotky: [`assets/`](assets/).

## CAD exporty (`cad/exports/`)

Zatím bez STEP/STL v tomto repu. Doplň exporty tištěných dílů z privátního Creo (nekopírovat `.prt`/`.asm`) a aktualizuj tuto tabulku.
