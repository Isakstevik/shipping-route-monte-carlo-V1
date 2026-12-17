# Shipping Voyage Monte Carlo: Asia to Northern Europe

I built this project to estimate how often a container ship would generate a negative voyage result on the westbound leg from Shanghai to Rotterdam, and to see which assumptions have the largest effect on that risk.

The model runs 100,000 simulations using historical freight rates, an estimate of marine fuel prices, and assumptions for vessel utilization and port delays. I also compare two routes, different freight market periods, and alternative utilization assumptions.

## Results

Across the six scenarios tested, the estimated probability of a negative voyage result ranges from 16.6% to 28.5%.

| Scenario | Probability of loss | Median voyage result |
| --- | ---: | ---: |
| Base case: Suez, Jul 2021–Aug 2026 | 16.6% | $6.5M |
| Excluding Jul 2021–Aug 2022 | 21.9% | $3.8M |
| Cape of Good Hope | 21.8% | $5.9M |
| Lower utilization in weak freight markets | 21.9% | $6.0M |
| Shorter sample and Cape routing | 28.4% | $3.1M |
| Shorter sample and linked utilization | 28.5% | $2.7M |

The base case has a median voyage result of $6.54M and a mean of $13.27M. The difference is largely explained by the high freight rates observed in 2021 and 2022. The 5th percentile is approximately −$1.46M.

At 85% utilization, 30 sea days, five port days and the other fixed baseline inputs, the break-even freight rate is approximately $1,703 per FEU (40-foot equivalent unit). It changes as costs, delays and utilization change.

These are conditional model estimates, not a forecast of the current market or a statistical confidence interval. The 100,000 simulations resample 62 historical monthly observations rather than representing 100,000 observed voyages.

## What I found

The period used to estimate freight rates makes a substantial difference. Excluding the first 14 months of the sample increases the probability of a negative result from 16.6% to 21.9% and reduces the median result by approximately $2.75M. Several freight observations are close to the fixed baseline break-even rate, so relatively small cost changes can affect the share of simulated voyages that end in a loss.

Under the routing assumptions tested, Suez produces a median result about $681,000 higher than the Cape route over the full sample. The Cape scenario adds ten sea days and assumes no Suez toll or war-risk premium. Keeping all other route assumptions fixed, the median results would be approximately equal if the Suez war-risk premium rose to about $931,000, or 1.9% of the assumed $50M vessel value. This comparison is based on voyage economics only; it does not capture the full security or operational implications of a routing decision.

Utilization is particularly important because it determines how much revenue can be earned against largely fixed voyage costs. I do not have observed route-level utilization data, so I tested a scenario where ships carry less cargo during months with below-median freight rates. This increases the estimated probability of loss by 5.3 percentage points in the full sample and 6.7 in the shorter sample. The relationship is an assumption, not an empirically estimated one.

## Sensitivity analysis

I changed one input or distribution at a time and measured the difference in the probability of loss between the low and high cases. The base case uses the full historical sample and Suez routing.

| Input | Range tested | Change in probability of loss |
| --- | --- | ---: |
| Utilization | Weak to strong distributions | 8.2 pp |
| Charter rate | $65,000–$90,500/day | 7.8 pp |
| Equipment cost | $100–$350/FEU | 7.6 pp |
| Sea days | 28–33 | 5.8 pp |
| Fuel consumption | 65–86 t/day | 4.6 pp |
| Origin terminal handling | $0–$150/FEU | 4.1 pp |
| War-risk premium | $100,000–$500,000 | 3.4 pp |
| Port delay | Low to high distributions | 2.6 pp |
| Port days | 4–7 | 2.0 pp |
| Suez toll | $400,000–$600,000 | 1.7 pp |
| Port dues | $80,000–$240,000/voyage | 1.3 pp |
| Carbon price (EUA) | $70–$110/t CO₂ | 1.0 pp |
| EU-bound leg fuel share | 0.7–0.9 | 0.7 pp |

The ranking depends on the ranges tested. It helped me identify which assumptions would benefit most from better data. For example, I would prioritize utilization and equipment costs over refining port dues within the ranges used here.

## How the model works

The model represents a carrier operating a time-chartered vessel on the Shanghai–Yantian–Tanjung Pelepas–Rotterdam leg.

```text
Voyage result = Revenue - Voyage costs
Revenue       = Freight rate per FEU × Loaded FEU
Loaded FEU    = Vessel capacity in TEU × Utilization / 2
Voyage costs  = Fuel + Charter hire + Port dues + Suez toll
                + War-risk insurance + EU ETS + FuelEU Maritime
                + Container equipment + Origin terminal handling
```

The base case sets origin terminal handling to zero, assuming that separately billed handling revenue covers this expense. A non-zero handling cost is tested in the sensitivity analysis. Crew, maintenance and hull insurance are assumed to be covered by charter hire.

The result is not total company profit or a round-trip result. The eastbound leg and corporate overhead are excluded.

### Sampling

- Freight rates and Brent crude prices are sampled together from the same calendar month, preserving their observed relationship. The historical fuel price is estimated by scaling the August 2026 VLSFO price by the ratio of historical to August 2026 Brent prices.
- Utilization follows a triangular distribution with minimum 70%, mode 85% and maximum 98%.
- Additional port delay follows a triangular distribution with minimum zero, mode one and maximum seven days.

The utilization and delay distributions are assumptions. Other inputs are fixed in the base simulation and varied separately in the sensitivity and scenario analysis.

### Reference vessel

I use NYK Venus, a 9,012 TEU container ship built in 2007, to represent a vessel of this size. It operates on an Asia–Northern Europe service from Southeast Asia rather than the exact Shanghai route modelled here. The model assumes no scrubber and uses VLSFO (very low sulphur fuel oil).

## Data and assumptions

| Input | Value or sample | Source or basis |
| --- | --- | --- |
| Freight rate | 62 observations | Drewry WCI, Shanghai–Rotterdam |
| Brent crude | Monthly observations | FRED, MCOILBRENTEU |
| VLSFO reference price | $822/t, Aug 2026 | Ship & Bunker, Singapore |
| Fuel consumption | 75.1 t/day | EU MRV 2025, NYK Venus; total fuel divided by days at sea |
| Charter hire | $76,500/day | MSI, Dec 2025 benchmark for a similar non-eco vessel |
| Sea days via Suez | 30 | Estimate based on ONE's published service schedule |
| Port days before delays | 5 | Assumption |
| Suez toll | $500,000 | Estimate based on published ranges |
| War-risk premium | $250,000 | Assumed 0.5% of $50M vessel value |
| EU ETS and FuelEU costs | About $335,000 at baseline | Model estimates using 2026 inputs; FuelEU uses a penalty-based approach |
| Container equipment | $200/FEU | Estimate for leasing and empty repositioning |
| Port dues | $30,000/call | Assumption |

I collected the freight observations from Drewry's weekly assessments as republished in the shipping press, using AI assistance during collection. I selected the first assessment of each month from July 2021 to August 2026. Of the 62 observations, 49 were read directly, seven were derived from subsequent reports and six were approximated using rounded percentage changes. The raw data file contains the source links and notes identifying the derived and approximate values.

The WCI revenue definition includes several surcharges associated with the costs represented in the model. Terminal handling charges are excluded from the index. The treatment of these charges and the other modelling decisions are explained in [decisions.md](decisions.md).

## Limitations

- The model covers only the westbound leg and excludes overhead. It cannot estimate full round-trip or company profitability.
- Freight observations are spot rates, not a mix of spot and long-term contract rates, and the historical sample covers several unusual market disruptions.
- Historical freight and fuel observations are combined with largely fixed cost and regulatory assumptions from 2025–26. This is not a reconstruction of actual historical voyage results.
- Utilization and port delays are based on assumed distributions, and the base case assumes utilization is independent of freight rates.
- Brent is a proxy for VLSFO, so it does not capture changes in the spread between crude and marine fuel prices.
- MRV total fuel includes some fuel used in port. Dividing it by sea days may overstate the at-sea consumption input; the model also adds a separate port fuel estimate.
- The reference ship is a proxy. Charter hire, equipment, insurance, port dues and regulatory costs are estimates or simplified calculations rather than verified voyage invoices.

## Repository and reproducibility

- `01_fuel_price.ipynb`: Brent price analysis and data preparation.
- `02_fuel_consumption.ipynb`: EU MRV analysis and reference vessel selection.
- `03_freight_rate.ipynb`: Freight rate analysis and data preparation.
- `10_monte_carlo.ipynb`: Voyage cost model, simulation, sensitivity analysis and scenarios.
- `data/raw/` and `data/processed/`: Original and processed data.
- `decisions.md`: Input sources, assumptions and model development notes.

To run the simulation, open `10_monte_carlo.ipynb` in Google Colab and select **Runtime → Run all**. The model reads the processed data from the repository and uses random seed 42. The same inputs and data version are needed to reproduce the reported results.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Isakstevik/shipping-route-monte-carlo-V1/blob/main/notebook/10_monte_carlo.ipynb)
