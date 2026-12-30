# Optimization-Based Location Recommendation

You have five parcel lockers to place in a city. Where do they go?

Put them all in the busiest streets and most people are happy, but some neighborhoods get nothing. Spread them evenly and everyone walks a bit further. This project looks for the best compromises between the two and shows them on a map, so a person can pick one.

We tried it on parcel lockers in Kadıköy, Istanbul. It was our graduation project in Computer Engineering.

**[Read the report (PDF, 59 pages)](docs/graduation-report.pdf)**, supervised by Assist. Prof. Dr. Fabio Stroppa at Kadir Has University.

![The dashboard: a chart of the alternatives on the left, the recommended lockers on a map of Kadıköy on the right](docs/images/dashboard.png)

*Blue dots are the recommended lockers, red ones already exist. The dashboard is in Turkish.*

## How it works

1. **Kadıköy becomes a grid.** 2,717 cells of 100 × 100 m, in 21 neighborhoods. Lockers can't go in 182 of them, but the people there still count.
2. **Every cell gets a demand score.** It starts from the population and goes up with what's nearby, such as bus stops, schools and banks.
3. **A genetic algorithm searches for good sets of locations.** We wrote [SPEA2](src/main/java/algorithm) in Java. It scores each set on two things:
    - **Distance:** how far people are from their nearest locker
    - **Fairness:** how much that distance differs between neighborhoods
4. **You choose.** There is no single best answer, so the result is a list of alternatives. A slider moves between "closer for most people" and "fairer for every neighborhood".

It can also take the existing lockers into account and only recommend new ones around them.

## How many lockers are enough?

We ran the algorithm 20 times for each number of lockers, starting from an empty map:

| Lockers | Typical distance to the nearest one |
|---:|---:|
| 1 | 2.4 km |
| 5 | 0.9 km |
| 10 | 0.7 km |
| 15 | 0.5 km |

The first few make the biggest difference. After that, each new locker helps less.

<sub>These are the solutions that do best on distance. "Typical" is the root mean square distance, weighted by demand. The raw numbers are in <a href="sections/figures/final_results/selected_config_summary.csv">this file</a>.</sub>

## Good to know

- Distances are straight lines, not walking routes.
- Demand is an estimate from population and nearby places. We had no real delivery data.

So treat the result as a good starting point, not a final decision.

## Run it

You need Java 17 or newer, Maven, Python 3 and Node.js.

```sh
pip install -r requirements.txt
cd parcel-locker-ui
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000), choose how many locations you want and press **Çalıştır** (Run). Five locations take about half a minute.

To run only the algorithm, use `mvn -q compile exec:java` in the main folder. The results go to `output/`.

## Where things are

| Folder | What's in it |
|---|---|
| [`src/main/java`](src/main/java) | The genetic algorithm |
| [`parcel-locker-ui`](parcel-locker-ui) | The dashboard (Next.js, TypeScript, Leaflet) |
| [`scripts`](scripts) and [`python`](python) | Data preparation, charts and analysis |
| [`data`](data) | The grid, the distances and the existing lockers |
| [`docs`](docs) | The [graduation report](docs/graduation-report.pdf) and technical notes, starting with [development notes](docs/DEVELOPMENT.md) |

## Team

[@hasntezcan](https://github.com/hasntezcan), [@sezowastaken](https://github.com/sezowastaken), [@umutk1-cloud](https://github.com/umutk1-cloud) and [@yigitpepex](https://github.com/yigitpepex)

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
