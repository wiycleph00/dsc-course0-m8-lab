# Aviation Accidents Analysis: Aircraft Safety for an Aviation Insurer

## Business problem

An aviation insurer wants to know which airplane makes and models have a **low rate of destruction** and a **low fraction of fatally or seriously injured people** when an accident happens, with separate recommendations for **small airplanes** and **large passenger airplanes**. The client also wants to understand which **conditions** affect accident severity.

## Data

- NTSB aviation accident data (`data/AviationData.csv`), 88,889 events from 1948 to 2023.
- Filters applied to match the client's request:
  - events from **1983 onwards** (40-year maximum lifetime of a make/model)
  - **airplanes only** (missing categories imputed from the make)
  - **professional builds only** (amateur-built aircraft removed)
  - makes with **at least 50 accidents**
- Final cleaned dataset: **59,663 accidents**, 56 makes (`data/AviationData_cleaned.csv`).

## Key measures

- `Total.Passengers`: estimated people on board = fatal + serious + minor + uninjured.
- `Frac.Fatal.Serious`: fraction of people on board fatally or seriously injured.
- `Destroyed`: 1 if the aircraft was destroyed, 0 otherwise (its mean = destruction rate).
- `Make.Model`: unique plane type identifier (196 model names are shared by several makes).
- `Size`: **Large** if the median number of people on board for that plane type is 20 or more, otherwise **Small**.

## Results

### Makes

![Makes with the lowest injury fraction](images/makes_injury.png)

|                   | Small airplanes (average: 0.28 injured, 21% destroyed) | Large airplanes (average: 0.10 injured, 11% destroyed) |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------ |
| Recommended makes | Maule, Aviat, Waco, Diamond                            | Boeing, Bombardier, Embraer                            |

### Plane types

![Large airplane models](images/large_models.png)

- **Large airplanes:** Boeing 777, Boeing 757-200 series, Bombardier CRJ (CL-600), Embraer EMB-145, Airbus A320-232 have the lowest injury fractions and destruction rates.
- **Small airplanes (at least 30 accidents):** Cessna 180/185, Piper PA-18 Super Cub, Piper PA-20, Maule M-4; Diamond DA42 is a good modern twin-engine option.

### Factors affecting accident severity

**Weather:** accidents in instrument conditions (IMC) are much more severe than in visual conditions (VMC): 0.68 vs 0.23 injured and 60% vs 17% destroyed for small planes (chi-square p-value close to 0).

![Weather condition](images/weather.png)

**Phase of flight:** landing and taxi accidents are frequent but rarely severe (less than 5% destroyed); maneuvering, climb, cruise and approach accidents are the most severe.

![Phase of flight](images/phase_of_flight.png)

**Number of engines:** twin-engine small planes look less safe overall, but they fly more often in IMC (19% vs 6%). In IMC, they are actually safer than single-engine planes (0.59 vs 0.72 injured).

## Recommendations

1. **Large airplanes:** prioritize Boeing (777, 757), Bombardier CRJ and Embraer EMB-145 fleets.
2. **Small airplanes:** prioritize Cessna 180/185, Piper PA-18/PA-20, Maule and Diamond aircraft.
3. **Pricing factors:** take into account how often an operator flies in IMC and whether its activity involves low-altitude maneuvering (agricultural work, aerobatics).

## Limitations

- The number of people on board is estimated from the injury columns.
- Many large plane types have only 10 to 25 accidents, so their confidence intervals are wide.
- The dataset contains accidents only: it does not give the number of flights, so it measures **severity when an accident happens**, not the probability of having an accident.

## Repository structure

- `Aviation_Accidents_Cleaning.ipynb`: loading, inspection, cleaning and derived measures
- `Aviation_Accidents_Data_Analysis.ipynb`: EDA, comparisons by make and model, factor analysis
- `data/`: raw and cleaned data
- `images/`: key visualizations used in this README
