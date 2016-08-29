## System Requirements:
1. Java 8
2. Gradle 2.10+

## Steps to Start Using Gatling DSE Stress Tool:
1. Clone git project: `git@github.com:riptano/gatling-dse-stress.git`
2. Run `gradle build` to create the gatling-dse-stress.jar in `build/libs/` or download the latest release jar from the [releases page](https://github.com/riptano/gatling-dse-stress/releases)
3. Open the `example-project` and place the jar built or downloaded into the `lib/` directory
4. Using IntelliJ or Eclipse open the `example-project` as a Gradle project
5. Review the example simulations in `src/main/scala/sims/`
6. Build the project w/ the example sims `gradle build`
7. Run a simulation by using `java -jar build/libs/gatling-stress-example-1.0.jar -s {sim}`