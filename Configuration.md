# Overview
Gatling DSE Stress utilizes the [TypeSafeHub Conf Library](https://github.com/typesafehub/config) which reads [HOCON](https://en.wikipedia.org/wiki/HOCON) formatted files.  HOCON is like JSON but more human readable and configurable limiting usage of quotes, comma's, etc...  The TypeSafeHub Conf lib also supports overriding values, merging of configurations and more making it a very flexible and simple library to use.

# Configuration Files
The gatling-dse-stress uses fallback hierachy for loading config files from System Property -> application.conf -> default.conf. To view the currently used configuration values us the `showConf` command (See: [[Command-Line-Usage]])

# Configuration Sections

**Note: If using v1.0.x please see [[Configuration-Legacy]]**

There are three mains sections used during the running of simulations: *general*, *cassandra* and *simulations*.  

### General
This section is used for any general or global config.  Currently that is only `dataDir` which is used to determine where FetchBaseData csv's should be saved.  The default for this is *./data* which corresponds to a subdirectory *data* at the same location of the built jar file.

### cassandra
This section is used for the DSE/Cassandra cluster configurations when creating a new DSE Cluster session. The following are the parameters and their usage:

| Name                                     | Default                                  | Description                              | Notes                                    |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| hosts                                    | "127.0.0.1" <br/>or "127.0.0.1,127.0.0.2" <br/>or ["127.0.0.1"] | List of hosts to connect to by the DSE driver. Can be single host, comma separated hosts or array of hosts.<br/>(Multiple hosts since  v1.1) |                                          |
| dcName                                   | datacenter1                              | Datacenter to bind to as the local DC    | If blank the first host found will determine the local DC |
| clusterName                              | Test Cluster                             | Cluster name                             |                                          |
| defaultConsistency                       | LOCAL_QUORUM                             | Default Consistency Level for all queries | Can be overridden manually in each simulation at the query level |
| **auth**                                 |                                          | Leaving username or password blank will connect w/o a login | Only works with PlainText user/password <br/> (Since  v1.1) |
| &nbsp;&nbsp;&nbsp;&nbsp;username         | None                                     | Username to be used with auth            |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;password         | None                                     | Password to be used with auth            |                                          |
| **poolingOptions**                       | None                                     | Subsection of Cassandra                  | Since  v1.1                              |
| &nbsp;&nbsp;&nbsp;&nbsp;local            |                                          |                                          |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coreConnections | 2                                        | Min connections to nodes in local DC     |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxConnections | 8                                        | Max connections to nodes in local DC     |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxRequestsPerConnection | 10000                                    | Max concurrent queries allowed per connection |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;remote           |                                          |                                          |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;coreConnections | 1                                        | Min connections to nodes in remote DCs   |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxConnections | 1                                        | Max connections to nodes in remote DCs   |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxRequestsPerConnection | 512                                      | Max concurrent queries allowed per connection |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;maxQueueSize     | 512                                      | Max number of requests to queue locally for each connection above |                                          |
| graphName                                | None                                     | Graph name                               |                                          |


### Simulations
The simulations section includes the setting parameters for used by the load generator, query builder and the fetching of base data.  The organization is:

```ini
simulations {
    simName {
        createKeyspace {}
        defaults {}
        scenarioName {}
    }
}
```

#### Fallback
When using the *SimConfig* class throughout your project you pass the *simName* and the *scenarioName* to use to find the setting parameters.  If a parameter does not exist under the *simName.scenatioName* path the parameter will be loaded from the *simName.defaults* path as a fallback.  This fallback method can be used to set the same *keyspace* or other global value across multiple scenarios.

For example:

```ini
simulations {
    orderdata {
        createKeyspace {...}       
        defaults {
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
See [[Load-Generators]] for more info on Load Generation types.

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
| Name                | Type    | Example           | Description                              | Notes                                    |
| ------------------- | ------- | ----------------- | ---------------------------------------- | ---------------------------------------- |
| tokenRangesPerHost  | int     | 10                | Number of token ranges to fetch data from each host | If 3 nodes are in cluster and 10 is value expected number of unique ranges for the cluster = 30 |
| paginationSize      | int     | 100               | Pagination size for querying for partition keys in ranges | Used to limit the load on the cluster during simulation prep |
| maxPartitionKeys    | int     | 500               | Max number of partition keys to fetch for each token range | Setting to 500 for 3 nodes with 10 token ranges = 15,000 partition keys |
| dataFile            | string  | orderRead.csv     | File to write partition keys to          | Will be saved in the `dataDir` location found in general section |
| appendToFile        | boolean | false             | Should the data file be rewritten on each simulation run or replaced with new keys each time |                                          |
| partitionKeyColumns | list    | [key, cKey]       | Partition Key columns for the table being read from | Must include all partition keys for the table, if a composite key is used list all columns |
| columnsToFetch      | list    | [key, cKey, name] | Columns to fetch from table              | Can include columns that are not part of the partition key |

### Creating Keyspace
Classes extending `BaseActions` class can use `createKeyspace()` function to create keyspace based on config parameters

```ini
simulations {
    orderdata {
        createKeyspace {
            topology = NetworkTopologyStrategy
            replication {
                dc1: 3
                dc2: 3
            }
        }       
        defaults {...}
     }
}
```
<br/>

#### \{simulationName}.createKeyspace

| Name     | Type   | Example                 | Description                              |
| -------- | ------ | ----------------------- | ---------------------------------------- |
| topology | String | NetworkTopologyStrategy | NetworkTopologyStrategy or SimpleStrategy |

**NetworkTopologyStrategy Replication:**

| Name                             | Type        | Example             | Description                              |
| -------------------------------- | ----------- | ------------------- | ---------------------------------------- |
| replication                      | \<section>  |                     |                                          |
| &nbsp;&nbsp;&nbsp;&nbsp;{dcName} | String: Int | dc1: 3 <br/> dc2: 3 | Key / Value pairs of <br/> &nbsp;&nbsp;&nbsp;&nbsp;{dcName}: {repFactor} |

**SimpleStrategy Replication:**

| Name        | Type | Example | Description       |
| ----------- | ---- | ------- | ----------------- |
| replication | Int  | 3       | Replication count |


# Overriding a Config setting Manually
You can override a configuration setting using a System Property when launching the jar that is built.  HOCON format converts a sub-section  to a dot notation.  For example the following:

```ini
cassandra {
  hosts = ["127.0.0.1"]
}
```
Would be edited by passing `-Dcassandra.hosts=10.0.0.1` when calling the jar as such:

```bash
java -Dcassandra.hosts=10.0.0.1 -jar gatling-dse-example.jar ...
```
or
```bash
java -Dcassandra.hosts.0=10.0.0.1 -Dcassandra.hosts.1=10.0.0.2 -jar gatling-dse-example.jar ...
```


For params that use a list notation like `partitionKeyColumns` appending a number to the dot notation should be used. For example:

```bash
java -Dsimulations.example.read.partitionKeyColumns.0=test \
-Dsimulations.example.read.partitionKeyColumns.1=me -jar  ...
```

This feature also works for the gatling [default configuration params](https://github.com/gatling/gatling/blob/master/gatling-core/src/main/resources/gatling-defaults.conf)
