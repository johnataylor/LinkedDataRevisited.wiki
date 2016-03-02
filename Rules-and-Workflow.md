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

For now we have an eval endpoint on the transformation service. The eval endpoint is similar to the merge endpoint except that it also "spins" a set of rules implemented as graph transformations (actually using SPARQL CONSTRUCT queries).

Needless to say the service doesn't understand the rules nor the data. Its all completely data driven.

In order to implement a workflow progression, take the definition (i.e. the initial instance state) from gist with a simple GET and then POST it along with the event(s) to the "eval" endpoint and you'll get back the updated instance state. Save this away somewhere and next time you have an event and need to evaluate to a new state.

Hints on cURL. use -k on windows (I don't seem to need this on my Mac) and -X for verb (GET is the default) send multiple files in MIME using -F "file=@<localname>" and use -o if you want the response dumped to a file.

Here is my test flow:

First I grab the definition/initial-instance:

    curl -o belseb.json https://gist.githubusercontent.com/johnataylor/ad7d21689b79a6134402/raw/4a3360b62a942060985c7b4c7eee7978a6
e2afa2/BelleAndSebastian.json -k

There are of course lots of ways to just grab this file - I just happened to use cURL on this occasion.

And then I grab an event:

    curl -o bel.json https://gist.githubusercontent.com/johnataylor/ad7d21689b79a6134402/raw/7f6781a1770814de79e7f43bb6cb5c66b31a9
0a2/BelleApproval.json -k

