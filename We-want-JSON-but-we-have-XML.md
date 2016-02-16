Imagine we start with the following XML that describes one of the books we have in our library.

    <?xml version="1.0" encoding="utf-8" ?>
      <book xmlns="http://schemas.example.org/library">
      <title>Transaction Processing: Concepts and Techniques</title>
      <authors>
        <author>Jim Gray</author>
        <author>Andreas Reuter</author>
      </authors>
      <isbn>1-55860-190-2</isbn>
      <publisher>Morgan Kaufmann</publisher>
      <published>1993</published>
    </book>

It's great that we have this data in a structured format, however, sadly, it's the wrong format, because we need JSON. JSON is a natural choice because, firstly, we need to make it available to our Web programmers who would like to consume it in JavaScript running in the Web browser. And secondly we will undoubtedly have another group within our organization that wants to apply some big-data style analytics. And this group will have recently adopted JSON as their favored data format because they have found that it works best with the various server-side scripting technologies they make heavy use of.

To create the JSON we are going to take a slightly roundabout route, the benefits of which will hopefully become clear as we develop more recipes. Specifically we are first going to translate this XML into a flattened graph serialization model called RDF. We don't need to be too concerned about all the details of RDF right now. Sufficient to say that RDF is a triple set data representation where the nodes and arcs of our graph are identified with URIs. RDF is not a data format exactly, rather it is a conceptual model that has in turn multiple well defined data formats. One of these, from many years ago, is XML based and another of which, from much more recently, is JSON based. The interesing thing about the JSON serialization is that it can be made to look like normal, regular JSON where conceptual objects in our model are actual objects in the JSON and conceptual properties in our model are actual properties in the JSON. This might sound all rather obvious, but there is a surprising amount of JSON kicking around that doesn't follow these basic rules and therefore, doesn't bind to programming languages like JavaScript in the seamless way you might have hoped for. And losing the seamless binding to code rather loses much of the point of adopting JSON in the first place.

For reference the XML representation is called RDFXML and the JSON representation is called JSON-LD. Both of these are industry standards. But to get started we are going to dig up another old industry standard, something of a blast-from-past perhaps, good old XSLT.

The first step is to write an XSLT transform that takes the XML snippet and turns it into an RDFXML document. It turns out that this is a fairly straightforward exercise, that is once we have got our heads around the quirks of RDFXML and reminded ourselves how to write XSLT. Here is our solution:

    <?xml version="1.0" encoding="utf-8" ?>
    <xsl:stylesheet
      xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
      xmlns:src="http://schemas.example.org/library"
      xmlns:library="http://schemas.example.org/library#"
      xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
      version="1.0">
      <xsl:param name="baseAddress" />
      <xsl:template match="/src:book">
        <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
          <library:Book>
            <xsl:attribute name="rdf:about">
              <xsl:value-of select="concat($baseAddress, src:isbn, '.json')"/>
            </xsl:attribute>
            <xsl:for-each select="*">
              <xsl:choose>
                <xsl:when test="self::src:authors">
                  <xsl:apply-templates select="src:author" />
                </xsl:when>
                <xsl:otherwise>
                  <xsl:element name="{concat('library:', local-name())}">
                    <xsl:value-of select="."/>
                  </xsl:element>
                </xsl:otherwise>
              </xsl:choose>
            </xsl:for-each>
          </library:Book>
        </rdf:RDF>
      </xsl:template>
      <xsl:template match="src:author">
        <library:author>
          <library:Author>
            <xsl:attribute name="rdf:about">
              <xsl:value-of select="concat($baseAddress, 'author/', ., '.json')" />
            </xsl:attribute>
            <library:name>
              <xsl:value-of select="."/>
            </library:name>
          </library:Author>
        </library:author>
      </xsl:template>
     </xsl:stylesheet>

Looking past the slightly weird syntax of XSLT we should note that there is something really significant going on here. What we are actually doing is manufacturing unique identifiers, specifically URIs, that represent the key domain concepts captured in that XML. Specifically, our little transformation creates URIs for the book and each of the authors. We were lucky enough here to be able to use properties we found in the data, but whatever tricks we find ourselves having to do, we should remember that it is the assignment of URIs to concepts buried in our XML that is the key to much of what follows. We don't actual care to much about the particular shape of the URIs, but what we do care about is that we have a consistent and repeatable way of creating them.

Anyhow, we said we were going to create JSON. Well as it turns out, we are just about there already. That is, now we have an RDFXML document we can load it into a RDF graph object and then just save it right out again, only this time, telling the system to save it as JSON. The only addition step we might need is to give that final process some hints so we can precisely control the final space the JSON takes. We do this by defining a JSON-LD context. This context can actually be of benefit to various agents that might like to process this JSON so its a good idea to keep it attached to the JSON we will produce, there are various ways to do this, but perhaps the simplest place to start is to just include it in the JSON under a special property that goes by the name of "@context". Here is the resulting JSON:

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

Generally code that deals with JSON is very good at ignoring what it doesn't understand and so we shouldn't be concerned about the various "@" properties; they are mainly there just to help disambiguate. Interestingly because they are there there was no accidental information loss from the original XML: we could easily reverse the process and create the XML we started with if we so desired.  

The code we use to do this transformation is all built out of Open-Source components. However, if you just want to give it a try, I've set up a service that does the work. The code for that service is here [TransformWebApplication](https://github.com/johnataylor/LinkedDataRevisited/tree/master/TransformWebApplication). Just save the original XML into a file called "Book1.xml" and then you can use the following command line:

    curl -X POST -T Book1.xml -o Book1.json http://transformwebapplication.azurewebsites.net/xml2json/808c53661b5efcca185d/Book.xslt/BookContext.json/Book

The raw sample XML is contained in the following gist [Sample XML](https://gist.github.com/johnataylor/7e84a230b6dbb1755236)

The various XSLT transforms are contained in the following gist [Metadata Repository](https://gist.github.com/johnataylor/808c53661b5efcca185d)
