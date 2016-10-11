## System Requirements
1. Java 8
1. Gradle 2.10+ (3.x recommended)
1. IDE (IntelliJ or Eclipse)

## Setup IntelliJ
1. Download IntelliJ Community Edition: https://www.jetbrains.com/idea/download/
1. Install the Scala Plugin: Preferences -> Plugins -> Install JetBrains Plugins -> Scala
1. Restart IntelliJ and follow instructions below

Note: Eclipse for Scala will also work, but IntelliJ is recommended

## Setup Gatling DSE Stress
The fastest way to get started with writing your first Simulations is to:

1. Clone the [Gatling DSE Sim Catalog ](https://github.com/riptano/gatling-dse-simcatalog) repo: `git clone https://github.com/riptano/gatling-dse-simcatalog`
1. Download the latest release jar from the [Gatling DSE Stress](https://github.com/riptano/gatling-dse-stress/releases) project
1. Open the `gatling-dse-simcatalog` and place the jar built or downloaded into the `lib/` directory
1. Using IntelliJ or Eclipse open the cloned `gatling-dse-simcatalog` as a Gradle project
1. Review the example simulations in `src/main/scala/sims/`
1. Build the project w/ the example sims: `gradle build`
1. List simulations in the built project: `java -cp build/libs/gatling-dse-simcatalog-1.0.jar Utils ListSims`
1. Run a simulation by using: `java -jar build/libs/gatling-dse-simcatalog-1.0.jar -s {simPath}` example `java -jar build/libs/gatling-dse-simcatalog-1.0.jar -s sims.examples.cql.CreateOrderSimulation`

## Next Steps
- Review example simulations in the [Gatling DSE Sim Catalog repo](https://github.com/riptano/gatling-dse-simcatalog)
- Read topics in this Wiki for more details on how to write your own Simulations
