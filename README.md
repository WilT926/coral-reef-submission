# Coral reefs under heat, fishing and starfish

Modelling and Simulation (DESE71019) coursework, Imperial College London, 2026.
William Tidmarsh and Naomi Simpson.

How much grazing does an Indo-Pacific coral reef need to stay coral-dominated as the sea warms, and what can reef managers do about it? The model is built up in four iterations: coral against seaweed, seasons and heatwaves, grazing fish that shelter in the reef, and crown-of-thorns starfish. The analysis and discussion are in the report; this repository holds the code behind it.

## Files

| File | What it is |
| --- | --- |
| `coral-simulation.nb` | The Mathematica notebook with all the code and outputs |
| `coral-simulation.pdf` | The same notebook as a PDF, for reading without Mathematica |
| `figures/` | The report's figures, saved by the last cell of the notebook |
| `today-heatwaves.gif` | Animation of the heavily fished reef under today's heatwaves (section 2.2) |
| `data/` | Data used in section 5.4 (see below) |

## Running it

Open `coral-simulation.nb` in Mathematica and choose Evaluation > Evaluate Notebook. It takes about 5 minutes, mostly because of the long heatwave runs. Keep the `data` folder next to the notebook, as section 5.4 reads from it.

Tested with Mathematica 15.0.1

## Data

- `data/gbr_central.txt`: NOAA Coral Reef Watch, Central GBR regional virtual station, daily sea temperature and heat stress (DHW) since 1985. From https://coralreefwatch.noaa.gov/product/vs/data/gbr_central.txt
- `data/aims_central.csv`: AIMS Long-Term Monitoring Program, central GBR hard coral cover by survey year, read off the figure in the 2025/26 annual summary report.

## GenAI

See the AI declaration in the report.
