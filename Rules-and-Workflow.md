#Rules and Business Process Automation

This couldn't be easier now - its all about calculating new state - we are going to SPIN rules expressed as discrete transforms (actually SPARQL CONSTRUCT statements) until no more new facts are inferred.

Algorithm is:

    while we have expanded the data
      for-each CONSTRUCT in repository
        execute the CONSTRUCT statement and merge the result back into the original

Rules are here:

https://gist.github.com/johnataylor/942a0b28ddc493188ccd

and example is here:

https://gist.github.com/johnataylor/ad7d21689b79a6134402

and this is running in the service - just POST an instance and the update(s) to the eval endpoint and you'll get back the new instance. _Fully worked example in the pipeline_

