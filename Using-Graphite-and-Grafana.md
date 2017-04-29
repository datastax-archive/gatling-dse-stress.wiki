# Overview
Gatling supports three methods of reporting metrics: 

1. Console output
2. Simulation log and HTML Report
3. Graphite or Graphite compatible database

When running a short scenario with limited number of overall queries using the simulation log w/ the HTML Report is a viable and simple option.  When you have a long simulation or many concurrent users/queries at the same time the Simulation log will grow to a size that makes using it for reporting unsustainable.

An alternative is using a Graphite compatible database storage and Graphana to build graphs of the metrics for your Simlation(s).  An added benefit to using Grafana is being able to watch your Simulation metrics in real time.  Gatling will send per second aggregated values for each of the metrics tracked which include total users, active users, 99/95/75/50 percentiles and OK/KO requests.  

There are many Graphite compatible databases on the market today, but this guide is going to focus on using InfluxDB and Grafana on a local OS X system.

#  Using InfluxDB and Grafana

### Installing via Homebrew
1. Install InfluxDB: `brew install influxdb`
2. Install Grafana: `brew install grafana`
3. 