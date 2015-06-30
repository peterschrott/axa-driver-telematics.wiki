- Start the sparkling shell:

    bin/sparkling-shell

- Start Flow:

    import org.apache.spark.h2o._
    val h2oContext = new H2OContext(sc).start()
    import h2oContext._

See: [h2o Sparkling Water doc](http://h2o-release.s3.amazonaws.com/sparkling-water/rel-1.3/1/index.html)