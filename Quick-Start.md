## System Requirements
1. Java 8
1. SBT
1. IntelliJ or Eclipse IDE (IntelliJ Recommended)

## Setup IntelliJ
1. Download IntelliJ Community Edition: https://www.jetbrains.com/idea/download/
1. Install the Scala Plugin: Preferences -> Plugins -> Install JetBrains Plugins -> Scala
1. Restart IntelliJ and follow instructions below

Note: Eclipse for Scala is also an option

## Setup Gatling DSE Stress
The fastest way to get started with writing your first Simulations is to:

1. Clone the [Gatling DSE Sim Catalog ](https://github.com/datastax/gatling-dse-simcatalog) repo: `git clone https://github.com/datastax/gatling-dse-simcatalog`
1. Using IntelliJ or Eclipse open the cloned `gatling-dse-simcatalog` as a SBT project
1. Review the example simulations in `src/main/scala/sims/`
1. Build the project w/ the example sims: `sbt assemblyLauncher`
1. List simulations in the built project: `build/gatling-dse-sims listSims`
1. Run a simulation by using: `build/gatling-dse-sims run {simPath}` example `build/gatling-dse-sims run sims.examples.cql.CreateOrderSimulation`

## Next Steps
- Review example simulations in the [Gatling DSE Sim Catalog repo](https://github.com/datastax/gatling-dse-simcatalog)
- Read topics in this Wiki for more details on how to write your own Simulations
