We have spend a lot of time crafting our data transformations such that the resulting JSON forms a natural and easy to use object model for the JavaScript programmer. However, binding our data to imperative code it is not the only game in town, in fact, for many of the most important aspects of our system imperative code would simply introduce too much coupling. We also want to be able to provide features to our users, who are not necessarily professional programmers, that allow them to customize the behavior of the software but at a very high level.

When we tug on this thread a little it turns out that both our desire for more maintainable engineering within our implementations and our requirements to build advanced customization features for our users depend on the ability to query the application data.

A large part of the agenda of normalizing all our data into JSON-LD is that it has made it easy to query. However, our query is not going to be in terms of the regular JSON structures we have previously seen, instead we are going to look at the JSON we have through the lens of an RDF data set.

Consider, for example, our book example:

    {
      "@id": "http://example.org/book/1-55860-190-2.json",
      "@type": "Book",
      "authors": [
        {
          "@id": "http://example.org/book/author/Jim%20Gray.json",
          "@type": "Author",
          "name": "Jim Gray"
        },
        {
          "@id": "http://example.org/book/author/Andreas%20Reuter.json",
          "@type": "Author",
          "name": "Andreas Reuter"
        }
      ],
      "isbn": "1-55860-190-2",
      "published": "1993",
      "publisher": "Morgan Kaufmann",
      "title": "Transaction Processing: Concepts and Techniques",
      "@context": {
        "@vocab": "http://schemas.example.org/library#",
        "authors": {
          "@id": "author",
          "@container": "@set"
        },
        "books": "@graph"
      }
    }

Viewing this as an RDF data set means seeing it as a series of statements or assertions. Each of these statements consists, rather like regular English language sentences, of a subject, predicate and object. This view on the data naturally assumes the explicit identity of the subjects and objects. And naturally, as in regular language, the object of one statement might well be the subject of another.

Here, then, are the statements in this JSON (shortening the @id URIs so they fit on the page):

| Subject                                | Predicate | Object                                            |
|----------------------------------------|-----------|---------------------------------------------------|
| .../book/1-55860-190-2.json            | @type     | Book                                              |
| .../book/1-55860-190-2.json            | author    | .../book/author/Jim%20Gray.json                   |
| .../book/1-55860-190-2.json            | author    | .../book/author/Andreas%20Reuter.json             |
| .../book/1-55860-190-2.json            | title     | "Transaction Processing: Concepts and Techniques" |
| .../book/1-55860-190-2.json            | isbn      | "1-55860-190-2"                                   |
| .../book/1-55860-190-2.json            | published | "1993"                                            |
| .../book/1-55860-190-2.json            | publisher | "Morgan Kaufmann"                                 |
| .../book/author/Jim%20Gray.json        | @type     | Author                                            |
| .../book/author/Jim%20Gray.json        | name      | "Jim Gray"                                        |
| .../book/author/Andreas%20Reuter.json  | @type     | Author                                            |
| .../book/author/Andreas%20Reuter.json  | name      | "Andreas Reuter"                                  |

Seeing the data in this tabular form and it's not too hard to imagine how we can now query it. The fundamental process is one of matching expressions against the data where the expressions have either a fixed term that must match or a variable that can take on any value. We will indicate variables with a preceding "?" character. For example, the following expression:

    ?book author ?author .

Will match the following:

| Subject                                | Predicate | Object                                            |
|----------------------------------------|-----------|---------------------------------------------------|
| .../book/1-55860-190-2.json            | author    | .../book/author/Jim%20Gray.json                   |
| .../book/1-55860-190-2.json            | author    | .../book/author/Andreas%20Reuter.json             |

Or the expression:

    ?book @type Book

Will list all the books we have in our library (assuming, of course, that we have [Merged](/johnataylor/LinkedDataRevisited/wiki/Merging) all our book data sets into the one big data set.) 

More advanced queries might combine several expressions together, where a variable of the same name used across the set of expressions represents a join. For example:

    ?book title "Transaction Processing: Concepts and Techniques" .
    ?book author ?author .
    ?author name ?name .

would give us the names of the authors of the book titled "Transaction Processing: Concepts and Techniques".

As it turns out implementing this pattern matching query logic based on variable binding is relatively straight forward. Significantly easier than, for example, implementing a SQL query engine. Perhaps even simpler than implementing an XPath query engine. Perhaps that's a little ironic given that what we have here is a graph query capability whereas the SQL and XPath queries are limited to a relational model and a tree structure respectfully.

TODO:

* introduce the notion of query on a triple set - refer to O'Reilly book

* introduce C# implementation (and the JavaScript implementation if we can find it again!)

* introduce SPARQL (and set up an endpoint where we can cURL some examples)

* introduce the notion of a SPARQL CONSTRUCT statement where the result of the graph query is another graph (that can, naturally, be merged back into the original graph)

