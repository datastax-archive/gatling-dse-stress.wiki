# Overview
Gatling DSE Stress utilizes the [TypeSafeHub Conf Library](https://github.com/typesafehub/config) which reads [HOCON](https://en.wikipedia.org/wiki/HOCON) formatted files.  HOCON is like JSON but more human readable and configurable limiting usage of quotes, comma's, etc...  The TypeSafeHub Conf lib also supports overriding values, merging of configurations and more making it a very flexible and simple library to use.

# Configuration Files
The gatling-dse-stress uses fallback hierachy for loading config files from System Property -> application.conf -> default.conf.  default.conf is bundled in the jar and in your simulation project it's best to have include the following at the top of your application.conf file: `include "default"` or you will need to define every setting


# Configuration Sections
There are three mains sections used during the running of simulations: *general*, *cassandra* and *simulations*.  

### General
This section is used for any general or global config.  Currently that is only `dataDir` which is used to determine where baseData csv's should be saved.  The default for this is *./data* which corresponds to a subdirectory *data* at the same location of the built jar file.

### Cassandra
This section is used for the DSE/Cassandra cluster configurations when creating a new DSE Cluster session. The following are the parameters and their usage:

| Name | Default | Description | Notes |
| ---- | ------- | ----------- | ----- |
| hosts | "127.0.0.1"   |  List of hosts to connect to by the DSE driver. | Must be quoted multiple hosts comma separated
| dcName | datacenter1 | Datacenter to bind to as the local DC | If blank the first host found will determine the local DC |
| clusterName | Test Cluster | Cluster name | |
| defaultConsistency | LOCAL_QUORUM | Default Consistency Level for all queries | Can be overridden manually in each simulation at the query level |
| username | None   | Username to be used with auth | Leaving username or password blank will connect w/o a login |
| password | None   | Password to be used with auth | Leaving username or password blank will connect w/o a login |

### Simulations
The simulations section includes the setting parameters for used by the load generator, query builder and the fetching of base data.  The organization is:

```ini
simulations {
    simGroup {
        default {}
        simName {}
    }
}
```

#### Fallback
When using the *SimConfig* class throughout your project you pass the *simGroup* and the *simName* to use to find the setting parameters.  If a parameter does not exist under the *simGroup.simName* path the parameter will be loaded from the *simGroup.default* path as a fallback.  This fallback method can be used to set the same *keyspace* or other global value across multiple simulations or scenarios.

For example:

```ini
simulations {
    orderdata {
        default {
            usersRampTime = 5s
            usersConstantTime = 30s
            usersConstantCnt = 1
        }
        orderRead {
            usersConstantTime = 5m
            usersConstantCnt = 1000
        }
    }
}
```
With the above config is used the with the loadGenerator class the *orderRead* load will have:
- rampTime: 5 seconds
- usersConstantTime: 5 minutes
- usersConstantCnt: 1000


#### Load Generator Settings

| Name          | Type | Example | Description                              | Notes                                   |
| ------------- | ---- | ------- | ---------------------------------------- | --------------------------------------- |
| usersRampTime | time | 10s     | Ramp up time to gradually reach number of users in usersConstantCnt | Time aliases are accepted: 10s, 15m, 1h |
| usersConstantTime | time | 10m | Once ramp is complete how long to run load | Time aliases are accepted: 10s, 15m, 1h
| usersConstantCnt | int | 1500  |Number of constant count of users after rampUp | Must be used with rampUpToConstant
| usersPercentage | int | 60 |Percentage of constant count to use for scenario | Must be used with rampUpToPercentage |

#### Query Settings
Name | Type | Description | Notes |
|----|------|-------|-------|
| keyspace | string | Keyspace to use for QueryBuilder and more | |
| table |  string | Table to use for QueryBuilder | Can be manually set in Actions classes if using more than one table |

#### Fetching Base Data for Read Simulations
Name | Type | Example | Description | Notes |
|----|------|---------|-------------|-------|
| tokenRangesPerHost | int | 10 | Number of token ranges to fetch data from each host | If 3 nodes are in cluster and 10 is value expected number of unique ranges for the cluster = 30 |
| paginationSize | int | 100 |Pagination size for querying for partition keys in ranges | Used to limit the load on the cluster during simulation prep |
| maxPartitionKeys | int | 500 |Max number of partition keys to fetch for each token range | Setting to 500 for 3 nodes with 10 token ranges = 15,000 partition keys |
| dataFile | string| orderRead.csv | File to write partition keys to | Will be saved in the `dataDir` location found in general section |
| appendToFile | boolean |false | Should the data file be rewritten on each simulation run or replaced with new keys each time | |
| partitionKeyColumns | list | [key, cKey] |  Partition Key columns for the table being read from | Must include all partition keys for the table, if a composite key is used list all columns |
| columnsToFetch | list | [key, cKey, name] |  Columns to fetch from table | Can include columns that are not part of the partition key |


# Overriding a Config setting Manually
You can override a configuration setting using a System Property when launching the jar that is built.  HOCON format converts a sub-section  to a dot notation.  For example the following:

```ini
cassandra {
  hosts = "127.0.0.1"
}
```
Would be edited by passing `-Dcassandra.hosts=10.0.0.1` when calling the jar as such:

```bash
java -Dcassandra.hosts=10.0.0.1 -jar gatling-dse-example.jar ...
```

For params that use a list notation like `partitionKeyColumns` appending a number to the dot notation should be used. For example:

```bash
java -Dsimulations.example.read.partitionKeyColumns.0=test \
-Dsimulations.example.read.partitionKeyColumns.1=me -jar ...
```

This feature also works for the gatling [default configuration params](https://github.com/gatling/gatling/blob/master/gatling-core/src/main/resources/gatling-defaults.conf)
