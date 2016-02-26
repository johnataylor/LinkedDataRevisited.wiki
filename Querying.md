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

Here, then, are the statements in this JSON:

| Subject                                               | Predicate | Object                                               |
|-------------------------------------------------------|-----------|------------------------------------------------------|
| http://example.org/book/1-55860-190-2.json            | @type     | Book                                                 |
| http://example.org/book/1-55860-190-2.json            | author    | http://example.org/book/author/Jim%20Gray.json       |
| http://example.org/book/1-55860-190-2.json            | author    | http://example.org/book/author/Andreas%20Reuter.json |
| http://example.org/book/1-55860-190-2.json            | title     | "Transaction Processing: Concepts and Techniques"    |
| http://example.org/book/author/Jim%20Gray.json        | @type     | Author                                               |
| http://example.org/book/author/Jim%20Gray.json        | name      | "Jim Gray"                                           |
| http://example.org/book/author/Andreas%20Reuter.json  | @type     | Author                                               |
| http://example.org/book/author/Andreas%20Reuter.json  | name      | "Andreas Reuter"                                     |




* introduce the notion of query on a triple set - refer to O'Reilly book

* introduce C# implementation (and the JavaScript implementation if we can find it again!)

* introduce SPARQL (and set up an endpoint where we can cURL some examples)