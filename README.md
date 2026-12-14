# ani-presyo

`ani-presyo` is a Python library for analyzing farmgate and retail prices for
agricultural commodities. Give it price observations, and it can calculate
price spreads and markups, identify retail price spikes, and summarize
commodities in a regional basket.

The package analyzes data supplied by the user; it does not fetch live market
prices.

## Features

- Represent farmgate and retail price series with `CommoditySeries`.
- Model staple grains with a reference price ceiling using `StapleGrain`.
- Account for spoilage when calculating spreads for perishable crops using
  `PerishableCrop`.
- Group commodities by region with `RegionalMarketBasket`.
- Calculate percentage markups, format amounts as Philippine pesos, and
  summarize a commodity.

## UML class diagram

![ani-presyo UML class diagram](https://raw.githubusercontent.com/DS2C-G3-OOP/ds2c-oop-g3-finalproject/main/docs/ani-presyo-uml.svg)

The SVG above is included for PyPI, which displays Markdown images but does
not render Mermaid code blocks as diagrams. GitHub renders the Mermaid source
below:

```mermaid
classDiagram
    direction TB

    class CommoditySeries {
        +name: str
        +region: str
        +farmgate_prices: list~float~
        +retail_prices: list~float~
        +clean_prices()
        +compute_spreads()
        +detect_spikes(threshold)
        +average_retail_price()
    }

    class StapleGrain {
        +reference_ceiling: float
        +detect_spikes()
    }

    class PerishableCrop {
        +spoilage_factor: float
        +compute_spreads()
    }

    class RegionalMarketBasket {
        +region: str
        +add_commodity(item)
        +average_markup_pct()
        +flagged_commodities(threshold)
    }

    CommoditySeries <|-- StapleGrain
    CommoditySeries <|-- PerishableCrop
    RegionalMarketBasket "1" o-- "0..*" CommoditySeries : contains
```

The package also provides the standalone functions
`calculate_markup_pct()`, `format_php()`, and `summarize_commodity()`.

## Requirements

- Python 3.10 or later

## Install

Install the published package from PyPI:

```bash
python -m pip install ani-presyo
```

On Windows, use `py` in place of `python` if that is your Python launcher:

```powershell
py -m pip install ani-presyo
```

## Quick start

```python
from ani_presyo import (
    CommoditySeries,
    RegionalMarketBasket,
    calculate_markup_pct,
    format_php,
    summarize_commodity,
)

corn = CommoditySeries(
    "Yellow Corn",
    "Northern Mindanao",
    farmgate_prices=[18.0, 20.0],
    retail_prices=[30.0, 35.0],
)

basket = RegionalMarketBasket("Northern Mindanao", [corn])

print(corn.compute_spreads())  # [12.0, 15.0]
print(corn.average_retail_price())  # 32.5
print(calculate_markup_pct(18.0, 30.0))  # 66.67
print(format_php(corn.average_retail_price()))  # PHP 32.50
print(basket.average_markup_pct())
print(summarize_commodity(corn))
```

Each observation is a corresponding farmgate and retail price. The two price
lists must have equal lengths, and prices cannot be negative. Call
`clean_prices()` to remove observations where either price is zero.

## Price spike detection

`detect_spikes()` returns the zero-based indices of retail prices that have
increased by at least the threshold compared with the previous observation.
The default threshold is `0.25` (25%):

```python
corn.detect_spikes()  # Example result: []
```

`StapleGrain.detect_spikes()` also flags prices above its required
`reference_ceiling`. `PerishableCrop.compute_spreads()` adjusts farmgate prices
using its `spoilage_factor` (default `0.15`).

## Run the demo

From a source checkout, run:

```bash
python -m ani_presyo.demo
```

On Windows, you can use:

```powershell
py -m ani_presyo.demo
```

## Run tests

From the project root, install the development requirements and package in
editable mode, then run the test suite:

```bash
python -m pip install -r requirements-dev.txt
python -m pip install -e .
python -m pytest -v
```

On Windows, replace `python` with `py` if needed.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
