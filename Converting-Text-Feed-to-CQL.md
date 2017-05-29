## Overview

**Note: When using Gatling DSE Stress Framework v1.1+ the following steps are not required. See [[CQL-Auto-Type-Conversion]] for Scala to CQL types that are supported.**

<br/>
When using a CSV or other  feeder Gatling will read the value as a string regardless of the required CQL type.  If a string is pulled from the csv and the CQL expects a type such as an Int an error like the following will be evident along with a KO or bad query.

```
Error setting up prepared statement: Codec not found for requested 
operation: [int <-> java.lang.String]
```

## Example
If you have a csv file that looks like the following:

```csv
key_col,date_col,int_col
95cbd070-44e8-4d5b-8ba3-ee89d5ddf8a5,2016-09-15 14:03:32,25
ff57cca8-6ca0-4b67-bd44-34b09e2b9088,2016-09-16 12:03:32,50
```
and the CQL Schema is:

```
CREATE TABLE IF NOT EXISTS data_types (
	key_col uuid,
	date_col timestamp, 
	int_col int, 
	PRIMARY KEY (key_col)
);
```
the values must be converted from a String to the format expected by CQL.

## How to Convert
Gatling provides a *session* for each simulation's load user.  The Gatling session, like SSTables is immutable, but you can read values from the created session and create a new Gatling Session with values that have been converted to the native format that CQL accepts.

In the following code example each value is being read as a String using `session.get({key}).as[String]` this is required due to Gatling reading csv file values always as a string.  Once read the value can be converted to the correct format (UUID, Date, Int) and saved to the *newSession*.  Scala will auto-return the last variable listed making *newSession* the session and variables being read for all the Actions and execs from this code example on.

```scala
.feed(csv("feeddata/test_type.csv"))
.exec { session =>

    val format = new java.text.SimpleDateFormat("yyyy-MM-dd HH:mm:ss")

    val newSessionVars = Map(
       "key_col" -> UUID.fromString(session.get("key_col").as[String]),
       "date_col" -> format.parse(session.get("date_col").as[String]),
       "int_col" -> session.get("int_col").as[String].toInt
    )

    val newSession: Session = session.setAll(newSessionVars)
    //        println(newSession)
    newSession
}
.exec(.....Action....)
```