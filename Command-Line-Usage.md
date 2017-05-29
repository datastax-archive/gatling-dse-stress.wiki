# Overview
To run a simulation use `run` command with the simulation name as the second option.

```
{jar} run <simulationName> {options...}
```

To add 

Additional run options as well as commands are listed below.

## Commands

#### run \<simuluationName>
Run simulation class.  Simulation class can be full path or just class name. 

##### Additional options:

| Short | Long | Value | Description | 
| ---- | ------- | ------- | ----------- |  
| -no | --no-reports   | |   Runs simulation but does not generate reports. |
| -ro | --reports-only | \<folder> | Generates the reports for the simulation log file located in <folderName>. |
| -rf | --results-folder |\<path> | Uses <path> as the folder where results are stored. |
| -rd | --run-description | \<description> | A short <description> of the run to include in the report. |

#### listSims
List available simulations

#### showConf
Show configurations loaded based on files and command line details

#### stressVersion
Show version of Gatling DSE Stress framework

#### help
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

