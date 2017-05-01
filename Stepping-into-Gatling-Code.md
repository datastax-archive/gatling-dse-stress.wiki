By creating a unit test, you can run your gatling code from IntelliJ and step into breakpoints.  Handy for debugging.

Note: once you have some tests in your project, you may want to skip the test when you build (i.e., gradle build -x test)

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
