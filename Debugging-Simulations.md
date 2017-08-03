## Debugging Simulations in IDE

By creating a unit test, you can run your gatling code from an IDE such as IntelliJ and step into breakpoints. 

```
 import io.gatling.app.Gatling
 import io.gatling.core.config.GatlingPropertiesBuilder
 import org.scalatest.FlatSpec
 
 class ReadSimulationSpec extends FlatSpec {
   val props = new GatlingPropertiesBuilder

   "ReadCurrencyExchange 1501 Q20 " should "succeed with 0 failures" in {
     props.simulationClass("sims.mypackage.Simulation_ClassName") //put your class name here
     assert(Gatling.fromMap(props.build).equals(0))
      }
    }
```

Add com.github.maiflai.scalatest" to build.gradle in the plugins section
```
plugins {
    id 'scala'
    id 'idea'
    id 'eclipse'

    id "com.github.maiflai.scalatest" version "0.14"
}
```

Note: once you have some tests in your project, you may want to skip the test when you build (i.e., gradle build -x test)