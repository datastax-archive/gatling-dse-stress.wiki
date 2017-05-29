# Overview

Included in Gatling DSE Plugin v1.0+ is the auto-conversion of Scala values that can be converted to either the CQL type or the needed Java type.  Below are the conversions for each type supported.

### Auto Scala to CQL Type Conversions
| CQL Type | Scala Types Accepted | Examples | Notes |
| ---- | ------- | ----------- | ----- | 
| ascii | String | `"test"` |
| bigint | &#9642; Long <br/>&#9642;  Int <br/>&#9642;  Number <br/>&#9642;  String | &#9642; `1493485797L` <br/> &#9642;  `45` <br/> &#9642; `12.asInstanceOf[Number]`
| blob | &#9642; ByteBuffer <br/>&#9642;  Array[Byte] <br/>&#9642;  Byte | &#9642; `ByteBuffer.wrap(Array(12.toByte))`<br/>&#9642;  `Array(12.toByte)`<br/>&#9642; `12.toByte`
| boolean | &#9642; Boolean <br/>&#9642;  String <br/>&#9642;  Int | &#9642; `true` <br/>&#9642;  `"true"` <br/>&#9642;  `1` | 
| counter | &#9642; Long <br/>&#9642;  Int |  &#9642; `1L` <br/> &#9642; `1`
| date | &#9642; LocalDate <br/>&#9642;  Long <br/>&#9642;  Int <br/>&#9642;  String  | &#9642;  `new LocalDate(736813)` <br/> &#9642;  `1483299340813L` <br/> &#9642;  `12` <br/> &#9642;  `"2016-10-05"` 
| decimal | &#9642; Double <br/>&#9642;  Long <br/>&#9642;  BigDecimal <br/>&#9642;  String | &#9642; `12.0` <br/>&#9642; `12L` <br/>&#9642; `BigDecimal(1).bigDecimal` <br/>&#9642;  `"1.01"`
| double | &#9642; Double <br/>&#9642;  Int <br/>&#9642;  String |  &#9642; `14.12` <br/>&#9642; `12L` <br/>&#9642; `"12"`
| float | &#9642; Float <br/>&#9642;  Double <br/>&#9642;  Int <br/>&#9642;  String |&#9642; `12.1` <br/>&#9642; `1483299340813.12`<br/>&#9642; `12`<br/>&#9642; `"12"`
| inet | &#9642; InetAddress <br/>&#9642;  String | &#9642;  `InetAddress.getLocalhost()` <br/> &#9642;  `"127.0.0.1"`
| int | &#9642; Int <br/>&#9642;  String | &#9642;  `1` <br/>&#9642;  `"5"` | 
| list | &#9642; List[Any] <br/>&#9642; util.List[Any] <br/>&#9642; Seq[Any] | &#9642; `List(1, 2)` <br/> &#9642; `util.List[Int](1, 2)` <br/> &#9642; `Seq(1, 2)`
| map | &#9642; Map[Any, Any] <br/> &#9642; util.Map[Any, Any] | &#9642; `Map("test" -> true)` <br/> &#9642; `util.Map[String, Boolean]("test" -> true)`
| set | &#9642;  Array[Any] <br/>&#9642; util.Array[Any] <br/> &#9642; Seq[Any] | &#9642; `Set1, 2)` <br/> &#9642; `util.Set[Int](1, 2)` <br/> &#9642; `Seq(1, 2)`
| smallint | &#9642; Int <br/>&#9642;  Short <br/>&#9642;  String | &#9642; `12`<br/> &#9642; `12`<br/> &#9642; `"12"`
| text | String | `"test"`
| time | &#9642; Long <br/>&#9642;  String | &#9642; `12030L` <br/>&#9642; `"01:01:01"` or `"01:01:01.343"`
| timestamp | &#9642; Long <br/>&#9642;  String <br/>&#9642;  Date | &#9642; `1483299340813L`<br/>&#9642;  `"2008-03-01T13:00:00Z"` or `"2016-10-05"`<br/>&#9642; `new java.util.Date()`
| timeuuid | &#9642; UUID <br/>&#9642;  String |  &#9642; `UUIDs.timeBased()` <br/>&#9642; `"3cf024ee-2cff-11e7-93ae-92361f002671"`
| tinyint | &#9642; Int <br/>&#9642;  Byte <br/>&#9642;  String | &#9642; `12` <br/>&#9642; `12.toByte`<br/>&#9642; `"12"`
| tuple | TupleValue | `tupleType.newValue("one", "two")`
| uuid | &#9642; UUID <br/>&#9642;  String | &#9642; `UUIDs.random()` <br/>&#9642; `"252a3806-b8be-42d3-929d-4cbb380a433e"`
| udt | UDTValue | ```addressType.newValue().setString("firstname", "John")```
| varchar | String | `"test"`
| varint | &#9642; Int <br/>&#9642;  Long <br/>&#9642;  String <br/>&#9642;  BigInteger |  &#9642; `12` <br/>&#9642;  `15L`<br/>&#9642; `"12"`<br/>&#9642;  `BigInteger.valueOf(12L)` |

**Special Params**

| CQL Type | Scala Types Accepted | Notes |
| ---- | ------- | ----------- |
| null | null | When explicitly sending a `null` value through a feed a `null`/delete field will be sent to the cluster |
| * | None | When setting a None in the feed or Gatling session the field will be unset before sending to the cluster |
