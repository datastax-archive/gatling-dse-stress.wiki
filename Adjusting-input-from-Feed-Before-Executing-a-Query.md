I had a situation where I wanted to take a single input value from my feeder and play with the values before using it to execute a query.  Here's an example:

```scala
def readSingleToMany : ChainBuilder  = {
  group(Groups.SELECT) {
    exec(
      exec(session => {
        val singleValue = session("SingleValue").as[String]
        val multipleValues = someMethodThatConvertsSingleValuesToMultiple(singleValue)
        val query =
          "SELECT idx_col1, idx_col2, idx_col3, xml_doc_id_nbr " +
            s"FROM " + keyspace + "." + table + " " +
            "WHERE idx_col1 = ? " +
            "AND idx_col2 IN ( " + multipleValues + ") " +
            "LIMIT 1;"

        logger.debug(query)
        session.set("query", query)
      }),
      exec(
        cql(table)
          .executeCql("${query}")
          .check(rowCount greaterThanOrEqual 1) // should return 1 row
      )
    )
  }
}
```

Additionally you may keep the query logic in an Action, but create a new variable on-the-fly with the following

```scala
def readSingleToMany : ChainBuilder  = {
    exec(session => {
      session.set("MultipleValues", someMethodThatConvertsSingleValuesToMultiple(session("SingleValue").as[String]))
    })
  }
}
```

Now the session has a variable called `MultipleValues` with the transformed version of `SingleValue`.
