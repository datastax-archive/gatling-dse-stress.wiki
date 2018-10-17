Gatling supports three methods of reporting metrics: 

1. Console output
2. Simulation log and HTML Report
3. Graphite or Graphite compatible database

When running a short scenario with limited number of overall queries using the simulation log w/ the HTML Report is a viable and simple option. When you have a long simulation or many concurrent users/queries at the same time the Simulation log will grow to a size that makes using it for reporting unsustainable (ie it could take tens of hours to process).

An alternative is using a Graphite compatible database storage and Graphana to build graphs of the metrics for your Simlation(s).  An added benefit to using Grafana is being able to watch your Simulation metrics in real time.  Gatling will send per second aggregated values for each of the metrics tracked which include total users, active users, 99/95/75/50 percentiles and OK/KO requests.  

To learn more about setting up Gatling to work with graphite visit: https://gatling.io/docs/2.3/realtime_monitoring/
