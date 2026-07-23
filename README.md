# hw-optical-flow-module

Modul **optického snímání pohybu (optical flow)** — HW krabička použitelná i mimo R-MODUS.

Součást katalogu: [R-MODUS](https://github.com/R-MODUS) · kontext: [doc-thesis](https://github.com/R-MODUS/doc-thesis)

<p align="center">
  <img src="variants/pmw3901/assets/optical-flow-module.png" alt="Optical flow modul" width="320"/>
</p>

## Účel

Doplňková odometrie ze snímání textury podlahy (typicky když motory nemají enkodéry). Senzor komunikuje po **SPI**; driver patří do hostitelského projektu — **toto repo je bez softwaru**.

## Varianty

| Složka | Stav | Popis |
| --- | --- | --- |
| [`variants/pmw3901`](variants/pmw3901/) | aktivní | PMW3901, JST-PH 6-pin |

## Verzování

Verze = **Git tagy** / GitHub Releases. Žádný ruční `VERSION`.

## Rychlý start

1. Sestav variantu `pmw3901` (CAD exporty doplň z privátního Creo).
2. Připoj SPI dle [`docs/interface.md`](docs/interface.md).
3. Nastav výšku nad podlahou a použij vlastní / existující SPI driver.

## Související (R-MODUS)

- [hw-nav-module](https://github.com/R-MODUS/hw-nav-module) — SPI konektor
- [hw-robot-platform](https://github.com/R-MODUS/hw-robot-platform)
- [sw-nav-module](https://github.com/R-MODUS/sw-nav-module) — volitelně fúze do EKF

## Licence

[MIT](LICENSE)
