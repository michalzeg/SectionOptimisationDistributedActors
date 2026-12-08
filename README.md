# SectionOptimisationDistributedActors

![image](https://github.com/user-attachments/assets/3e5faa64-bda2-4cf4-aa9f-5feef1940e5d)
<img width="1898" height="894" alt="image" src="https://github.com/user-attachments/assets/066ef77a-d28c-4969-86ae-c086d6ed3540" />
<img width="1889" height="921" alt="image" src="https://github.com/user-attachments/assets/46717e60-2ac2-4e2d-9254-a4b2bc8bad8e" />

A distributed steel‑beam cross‑section optimiser built on the **actor model** with [Microsoft Orleans](https://learn.microsoft.com/dotnet/orleans/).
A genetic algorithm searches for the lightest I‑section (two flanges and a web) for a continuous multi‑span beam. Each candidate section is checked against an allowable stress limit and a set of geometry rules. The expensive parts of the work, the finite element (FEM) analysis and the fitness evaluation, are spread across a cluster of stateless worker silos that you can scale out.

An Angular dashboard lets you set up a run, start it, and watch the best section improve generation by generation.

## How it works

```
 Angular dashboard ──HTTP──▶ Gateway (ASP.NET Core + Orleans client)
                                  │  MediatR commands / queries
                                  ▼
                        Coordinator silo  (stateful grain, MongoDB storage)
                                  │  [OneWay] Execute
                                  ▼
                       GeneticSolver silo (GeneticSharp)
                         │                         │
                         ▼                         ▼
              FemCalculator silos ×N     FitnessEvaluator silos ×N
              ([StatelessWorker])        ([StatelessWorker])
```

1. The **dashboard** sends `PUT /api/calculations/{id}` with the beam data (spans, length, load, unit weight, E, allowed stress) and the GA settings (population range, selection, crossover, mutation, stagnation termination).
2. The **Gateway** hands the request to the singleton **CoordinatorGrain**. That grain stores the run in MongoDB and starts the **GeneticSolverGrain** as a fire‑and‑forget call (`[OneWay]`).
3. The **GeneticSolver** encodes a section as a `FloatingPointChromosome` with 6 genes: bottom flange width and thickness, web height and thickness, top flange width and thickness. For every chromosome, the fitness function:
   - calls a **FemCalculatorGrain**, which builds a 2D beam model with pinned supports and applies the external load plus self‑weight. It then solves the model and returns the maximum normal stress and the total weight.
   - calls a **FitnessEvaluatorGrain**, which applies the specifications (stress ≤ allowed, flange/web proportions, widths, thicknesses). It returns `-TotalWeight` as the fitness, or `double.MinValue` if any rule fails.
4. After each generation, the best chromosome is analysed again and sent back to the Coordinator through `ReportProgress`. The dashboard polls `GET /api/calculations/{id}` to draw the chart, the section drawing and the results table.

## Repository layout

| Path | Description |
|---|---|
| `SectionOptimisation.Gateway` | ASP.NET Core API, Orleans client, Swagger. Also serves the built Angular app. |
| `SectionOptimisation.Application` | MediatR commands and queries (start, remove, list, progress). |
| `Coordinator/` | Stateful coordinator grain that keeps runs and progress history in MongoDB. |
| `GeneticSolver/` | Genetic algorithm (GeneticSharp) behind ports, with adapters that call the worker grains. |
| `FemCalculator/` | FEM beam analysis. Uses the prebuilt `FEM2D*` libraries in `FemCalculator.Domain/Binaries`. |
| `FitnessEvaluator/` | Rule‑based fitness built from specification classes. |
| `Infrastructure.Shared` | Orleans silo and client setup (localhost or MongoDB clustering), Serilog, a stateless grain executor. |
| `dashboard.client` | Angular 17 + NgRx + PrimeNG + Chart.js dashboard. |
| `build/` | Dockerfiles and `docker-compose.yml`. |

Each service uses the same split: `*.Grain` holds the grain interfaces and DTOs, `*.Silo` is the host and grain implementation, and `*.Domain` holds the business logic.

## Tech stack

.NET 8, Orleans 8, GeneticSharp, MathNet.Numerics, MediatR, Serilog, MongoDB (clustering and grain storage), Angular 17, NgRx, PrimeNG, Chart.js, Docker Compose.

## Running

### Docker Compose (recommended)

```bash
cd build
docker compose up --build
```

Then open **http://localhost:5200**. Swagger is at `/swagger`.

The compose file starts MongoDB, the Coordinator, the GeneticSolver, **5 FemCalculator replicas**, **5 FitnessEvaluator replicas** and the Gateway. To change how many workers run, edit `deploy.replicas` in [build/docker-compose.yml](build/docker-compose.yml). Inside containers the silos find each other through MongoDB membership (`MONGO` / `DBNAME` environment variables).

### Locally (development)

Outside a container, the silos use `UseLocalhostClustering()`. You need .NET 8 SDK, Node 20 and a MongoDB instance for the Coordinator's grain storage. Open `SectionOptimisationDistributedActors.sln` and start the silos (Coordinator, GeneticSolver, FemCalculator, FitnessEvaluator), then the Gateway. The Angular dev server (`npm start` in `dashboard.client`) runs on `localhost:4200`, which the Gateway's CORS policy allows.

## API

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/calculations` | List runs |
| `PUT` | `/api/calculations/{id}` | Start a run |
| `GET` | `/api/calculations/{id}` | Progress history of a run |
| `DELETE` | `/api/calculations/{id}` | Remove a run |

## License

See [LICENSE](LICENSE).
