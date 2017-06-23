## Simulation Shortcuts

When creating simulations including feeds and actions/queries many times the parameters used in the query are repeated multiple times in different formats.  This can require copy/paste being used many times and increase the time in creating new simulations.  Below are several shortcuts to limit the amount of effort and duplication.

#### Software Needed
An IDE, Atom (used in examples), TextMate, or SublimeText

### Creating Feed From CQL

Assuming we have a CQL Table schema of the following:

```
CREATE TABLE IF NOT EXISTS my_keyspace.my_table (
         spec_code text,
         timestamp timeuuid,
         event_type text,
         event_task text,
         PRIMARY KEY((spec_code), timestamp));
```
and the feed code needed is:

```scala
Map(
    "spec_code" -> System.nanoTime().toString.takeRight(12),
    "timestamp" -> UUIDs.timeBased(),
    "event_type" -> "RUN",
    "event_task" -> "THINGS"
)
```

Using Atom you can use the Find/Replace with RegEx pattern `(.*) (.*),` and replacing with `"$1" -> None,   // $2` to convert:

```
spec_code text,
timestamp timeuuid,
event_type text,
event_task text,
```
to

```scala
"spec_code" -> None,   // text
"timestamp" -> None,   // timeuuid
"event_type" -> None,   // text
"event_task" -> None,   // text
```

The `None` values will need to be changed to values wanted using Faker or other process. 

Note: Make sure the Use Regex option `.*` is selected to the right of the search params.

<br/>

### Creating QueryBuilder Values From CQL

Using the same CQL schema example above and wanting the following output:

```scala
private def writeSpecBase = QueryBuilder.insertInto(keyspace, tables.specs)
      .value("spec_code", raw(":spec_code"))
      .value("timestamp", raw(":timestamp"))
      .value("event_type", raw(":event_type"))
      .value("event_task", raw(":event_task"))
```

Using Atom you can use the Find/Replace with RegEx pattern `(.*) (.*),` and replacing with `.value("$1", raw(":$1")),` to convert:

```
spec_code text,
timestamp timeuuid,
event_type text,
event_task text,
```
to

```scala
.value("spec_code", raw(":spec_code")),
.value("timestamp", raw(":timestamp")),
.value("event_type", raw(":event_type")),
.value("event_task", raw(":event_task")),
```
<br/>

### Using the Right CQL Executor

See [[CQL Executors]]


