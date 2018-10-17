# Overview
To run a simulation use `run` command with the simulation name as the second option.

```
./gatling-dse-sims run <simulationName> {options...}
```

To set location of Java use `JAVA_HOME={path_to_java_parent_dir}`

To override config parameters found in the `application.conf` file use `JAVA_OPTS="-D.... -D...."`

Full Example:

```
JAVA_HOME=/opt/jre_18/ JAVA_OPTS="-Dcassandra.hosts=127.0.0.1 \
-Dcassandra.dcName=myDc" ./gatling-dse-sims run WriteLogSimulation
```
Alternatively in the current terminal session `export JAVA_HOME=...` and `export JAVA_OPTS...` can be run prior to `./gatling-dse-sims ...`


**Replacing the Entire Config**

To replace the entire configuration with a custom one first export the current configuration from the compiled jar/app

```
./gatling-dse-sims showConf > myconfig.conf
```
Edit the configuration as wanted, note that it uses [HOCON](https://en.wikipedia.org/wiki/HOCON) a superset of JSON.

Override the entire config by using `JAVA_OPTS="-Dconfig.file=myconfig.conf" ./gatling-dse-sims ...`

To verify the config is correct, it's recommended to use the `showConf` command in conjunction with on or more config changes and validate the parameters are showing as expected in the output.

## Commands

Additional run options as well as commands are listed below.

#### **run \<simuluationName>**
Run simulation class.  Simulation class can be full path or just class name. 

##### Additional options:

| Short | Long              | Value          | Description                              |
| ----- | ----------------- | -------------- | ---------------------------------------- |
| -no   | --no-reports      |                | Runs simulation but does not generate reports. |
| -ro   | --reports-only    | \<folder>      | Generates the reports for the simulation log file located in {resultsDir}\\\<folderName>. |
| -rf   | --results-folder  | \<path>        | Uses \<path> as the folder where results are stored. |
| -rd   | --run-description | \<description> | A short \<description> of the run to include in the report. |

#### **listSims**
List available simulations

#### **showConf**
Show configurations loaded based on files and command line details

#### **stressVersion**
Show version of Gatling DSE Stress framework

#### **help**
Show help *see below*

### Full Help Output

```
Gatling DSE
Usage:  [run|listSims|showConf|examples] <args>...

Command: run [options] <simulation>
Run Simulation
  <simulation>             Simulation class to run. Can be full path or just class name. *REQUIRED*
  -no, --no-reports        Runs simulation but does not generate reports.
  -ro, --reports-only <folder>
                           Generates the reports for the simulation log file located in <folderName>.
  -rf, --results-folder <path>
                           Uses <path> as the folder where results are stored.
  -rd, --run-description <description>
                           A short <description> of the run to include in the report.
Command: listSims
	List all simulations available.
Command: showConf
	Command: showConf [<section>]
        Show current configurations.
  <section>                Show section of conf including: all, general, cassandra, simulations, gatling, <custom>
Command: stressVersion
	Get version of Gatling DSE Stress framework.
```
