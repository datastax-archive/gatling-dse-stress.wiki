# Overview
Gatling DSE Stress utilizes the [TypeSafeHub Conf Library](https://github.com/typesafehub/config) which reads [HOCON](https://en.wikipedia.org/wiki/HOCON) formatted files.  HOCON is like JSON but more human readable and configurable limiting usage of quotes, comma's, etc...  The TypeSafeHub Conf lib also supports overriding values, merging of configurations and more making it a very flexible and simple library to use.

# Configuration Files
The gatling-dse-stress uses fallback hierachy for loading config files from System Property -> application.conf -> default.conf.  default.conf is bundled in the jar and in your simulation project it's best to have include the following at the top of your application.conf file: `include "default"` or you will need to define every setting


# Configuration Sections
There are three mains sections used during the running of simulations.  

### General
This section is used for any general or global config.  Currently that is only `dataDir` which is used to determine where baseData csv's should be saved.  The default for this is `./data` which corresponds to a subdirectory `data` at the same location of the built jar file.

### Cassandra
This section is used for the DSE/Cassandra cluster configurations when creating a new DSE Cluster session. The following are the parameters and their usage:

| Name | Default | Description | Notes |
|------|---------|-------------|-------|
| hosts | "127.0.0.1"        |  List of hosts to connect to by the DSE driver. | Must be quoted multiple hosts comma separated
| dcName | datacenter1 | Datacenter to bind to as the local DC | If blank the first host found will determine the local DC |
| clusterName | Test Cluster | Cluster name | |
| defaultConsistency | LOCAL_QUORUM | Default Consistency Level for all queries | Can be overridden manually in each simulation at the query level |
| username | "" | Username to be used with auth | Leaving username or password blank will connect w/o a login |
| password | "" | Password to be used with auth | Leaving username or password blank will connect w/o a login |

### Simulations
...


# Overriding a Config setting Manually
You can override a configuration setting using a System Property when launching the jar that is built.  HOCON format converts a sub-section  to a dot notation.  For example the following:

```
cassandra {
  hosts = "127.0.0.1"
}
```
Would be edited by passing `-Dcassandra.hosts=10.0.0.1` when calling the jar as such:
```
java -Dcassandra.hosts=10.0.0.1 -jar gatling-dse-example.jar ...
```

For params that use a list notation like `partitionKeyColumns` appending a number to the dot notation should be used. For example:
```
java -Dsimulations.example.read.partitionKeyColumns.0=test \
-Dsimulations.example.read.partitionKeyColumns.1=me -jar ...
```

This feature also works for the gatling [default configuration params](https://github.com/gatling/gatling/blob/master/gatling-core/src/main/resources/gatling-defaults.conf)
