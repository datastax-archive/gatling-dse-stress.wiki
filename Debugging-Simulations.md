By creating a unit test, you can run your gatling code from an IDE such as IntelliJ and step into breakpoints.

```scala
import io.gatling.app.Gatling
import io.gatling.core.config.GatlingPropertiesBuilder
import org.scalatest.FlatSpec
 
class ReadSimulationSpec extends FlatSpec {
   val props = new GatlingPropertiesBuilder

   "ReadCurrencyExchange 1501 Q20 " should "succeed with 0 failures" in {
        props.simulationClass("sims.mypackage.Simulation_ClassName") //put simulation full class path here
        assert(Gatling.fromMap(props.build).equals(0))
    }
}
```

Add org.scalatest to the compile groups in build.gradle.

```groovy
dependencies {
    compile group: 'org.scala-lang', name: 'scala-library', version: "${scalaVersion}.8"
    compile group: 'com.mashape.unirest', name: 'unirest-java', version: '1.4.9'
    compile group: 'org.json4s', name: "json4s-jackson_${scalaVersion}", version: '3.5.2'
    compile group: 'org.scalatest', name: 'scalatest_${scalaVersion}', version: '2.2.2'
. . .
}
```

Note: once you have some tests in your project, you may want to skip the test when you build (i.e., gradle build -x test) or add `@Ignore` above the `ReadSimulationSpec` class