# Rozhraní — optical flow

## Elektrika

| Parametr | Hodnota |
| --- | --- |
| Senzor (reference) | PMW3901 |
| Sběrnice | SPI |
| Konektor (reference) | JST-PH 6-pin |
| Napájení | dle breakout desky (ověř datasheet / modul) |

Pinout konkrétní varianty uveď v `variants/*/docs/` po zaměření kabelového svazku.

## Mechanika

| Parametr | Poznámka |
| --- | --- |
| Orientace | optika dolů k podlaze |
| Výška | kritická pro kvalitu měření — ladí se na platformě |

## SW v tomto repu

Žádný. SPI driver a odometrie patří do hostitele.
