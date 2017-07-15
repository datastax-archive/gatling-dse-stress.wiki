**Note**: This is for projects using Gatling DSE Stress Framework v1.0. 
Please see [[Using Custom ClusterBuilder Settings When Connecting to DSE]] for usage in Gatling DSE Stress Framework v1.1+

***

This was a case where we needed to specify specific cipher suites values to be able to connect to a cluster that would only allow 256-bit SSL connections.

I could see the getSSLContext code being helpful to folks.

Here are the imports:
```
import com.datastax.driver.core.JdkSSLOptions
import java.io.FileInputStream
import java.security.KeyStore
import javax.net.ssl.TrustManagerFactory
import javax.net.ssl.KeyManagerFactory
import javax.net.ssl.SSLContext
```

Then, when building the cluster, you can optionally pass these options:
```
    // add ssl if found
    val trustStoreFile: String = System.getProperty("javax.net.ssl.trustStore")
    if (trustStoreFile != null) {
      logger.debug("SSL trustStore found in passed properties using to connect to nodes")

      val cipherSuites = cassConf.getString("cipherSuites") //"TLS_RSA_WITH_AES_256_CBC_SHA"
      if (cipherSuites != null){

        val suites = cipherSuites.split(",")
        val trustStorePassword: String = System.getProperty("javax.net.ssl.trustStorePassword")
        val keyStoreFile: String = System.getProperty("javax.net.ssl.keyStore")
        val keyStorePassword: String = System.getProperty("javax.net.ssl.keyStorePassword")
        if (trustStorePassword.nonEmpty && keyStoreFile.nonEmpty && keyStorePassword.nonEmpty){

          val context : SSLContext = getSSLContext(trustStoreFile, trustStorePassword, keyStoreFile, keyStorePassword)
          val opts : JdkSSLOptions = JdkSSLOptions.builder.withSSLContext(context).withCipherSuites(suites).build
          clusterBuilder.withSSL(opts)
          logger.debug("CipherSuites value found in config -- adding additional SSL options")

        } else {

          clusterBuilder.withSSL
          logger.debug("CipherSuites value found in config but missing trust store password, key store file or key store password values -- initializing with no additional options")

        }

      } else {

        clusterBuilder.withSSL

      }

    }

  @throws[Exception]
  private def getSSLContext(truststorePath: String, truststorePassword: String, keystorePath: String, keystorePassword: String) : SSLContext = {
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
```