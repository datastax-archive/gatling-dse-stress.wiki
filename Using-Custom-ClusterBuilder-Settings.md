In Gatling DSE Stress v1.1+ it's possible to add to or override the default settings used when creating the ClusterBuilder. As long as the driver component options are added in your Simulation code before the `cqlConfig` variable is used (usually in the `setUp` section), this is possible due to Scala's `lazy val` loading. 

## Example of Setting SpeculativeExecutionPolicy

```scala
class ReadOrderSimulation extends BaseSimulation {

  val simName = "examples"
  val scenarioName = "readOrder"

  val simConf = new SimConfig(conf, simName, scenarioName)

  val cBuilder = cass.getBuilder
  cBuilder.withSpeculativeExecutionPolicy(new ConstantSpeculativeExecutionPolicy(
    500, // delay before a new execution is launched
    2    // maximum number of executions
  ))

...
```

## Example of Adding Custom SSL Certificate Usage

There are cases where it's required to specify specific cipher suites values to be able to connect to a cluster that would only allow 256-bit SSL connections.  The example below is a modified version of [[Advanced SSL Usage with Gatling Stress v1.0]] provided by Jim Hatcher. 

The below assumes that all parameters for SSL including the files and password are stored in the application.conf and enable command line overrides ([read more](https://github.com/datastax/gatling-dse-stress/wiki/Configuration#overriding-a-config-setting-manually)).

### application.conf
```
cassandra {
...
   ssl {
     cipherSuites = TLS_RSA_WITH_AES_256_CBC_SHA
     trustStore = /opt/ssl/trustStore.jks
     trustStorePassword = null
     keyStore = /opt/ssl/keyStore.jks
     keyStorePassword = null
   }
}
```

### Simulation Code
```scala
class ReadOrderSimulation extends BaseSimulation {

  val simName = "examples"
  val scenarioName = "readOrder"

  val simConf = new SimConfig(conf, simName, scenarioName)

  if (simConf.cassandraConfExists("ssl")) {

    val cBuilder = cass.getBuilder

    val cipherSuites = simConf.getCassandraConfStr("ssl.cipherSuites").split(",") //"TLS_RSA_WITH_AES_256_CBC_SHA"
    val trustStoreFile: String = simConf.getCassandraConfStr("ssl.trustStore")
    val trustStorePassword: String = simConf.getCassandraConfStr("ssl.trustStorePassword")
    val keyStoreFile: String = simConf.getCassandraConfStr("ssl.keyStore")
    val keyStorePassword: String = simConf.getCassandraConfStr("ssl.keyStorePassword")

    if (trustStorePassword.nonEmpty && keyStoreFile.nonEmpty && keyStorePassword.nonEmpty) {
      val context: SSLContext = SslCtx(trustStoreFile, trustStorePassword, keyStoreFile, keyStorePassword)
      val opts: JdkSSLOptions = JdkSSLOptions.builder.withSSLContext(context).withCipherSuites(cipherSuites).build
      cBuilder.withSSL(opts)
      logger.debug("CipherSuites value found in config -- adding additional SSL options")
    }
  }

  ....
}
```

### SSL Context Object
Objects in Scala are like static functions in Java. Below is the object to create SSLContext.

```scala
object SslCtx {

  def apply(truststorePath: String, truststorePassword: String, keystorePath: String, keystorePassword: String): SSLContext = {

    val tsf = new FileInputStream(truststorePath)
    val ksf = new FileInputStream(keystorePath)

    val ts = KeyStore.getInstance("JKS")
    ts.load(tsf, truststorePassword.toCharArray)

    val tmf = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm)
    tmf.init(ts)

    val ks = KeyStore.getInstance("JKS")
    ks.load(ksf, keystorePassword.toCharArray)

    val kmf = KeyManagerFactory.getInstance(KeyManagerFactory.getDefaultAlgorithm)
    kmf.init(ks, keystorePassword.toCharArray)

    val ctx = SSLContext.getInstance("TLS")
    ctx.init(kmf.getKeyManagers, tmf.getTrustManagers, null)
    ctx
  }
}
```
