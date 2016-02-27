
Following the basic idea described in [JSON 2 XML](/johnataylor/LinkedDataRevisited/wiki/XML-2-JSON) lets look at a real world example.

The scenario we are dealing with is the NuGet Package Management system for the .NET platform. [nuget.org](http://nuget.org) is a package repository and in order to support the ability of clients to decide which particular version of a package will be compatible the client needs to first access metadata about the package available from this remote package repository. This metadata is largely derived from an XML file contained in the package. This XML file is called the nuspec and the requirement was to make this metadata combined with some additional metadata available on the network as JSON. So at the heart of the implementation on the server is a translation between XML and JSON.

When this new metadata feed was implemented there was already a substantial number of packages in the system. But as anyone who has had to deal with legacy data knows, there are always some surprises when we start to dig into the problem, this one was particular odd: it appeared the developers who had originally put the old system together had missed the point on namespaces, in fact, they had managed to change the namespace in the XML for every release of the client tools and there had been quite a number of releases. So the first step was rather unusual: we are simply going to preprocess all the XML and normalize the namespaces. Because we understand the limited context this is a safe thing to do. But this experience was very illustrative, although its highly unlikely that you will come across a confusion exactly like this, you should expect to come across _something_ odd when you are dealing with historical data.

But if you should ever need this here is the [namespace normalizing XSLT](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/xslt/normalizeNuspecNamespace.xslt)

XSLT is very good at dealing with high level structural transformations but not so great at dealing individual fields. Regular imperative code is a far better tool. As it happened the implementation of XSLT used here allowed for adding extensions in code.

One of the points made in [JSON 2 XML](/johnataylor/LinkedDataRevisited/wiki/XML-2-JSON) was that the consistent creation of URIs was of the utmost importance. The NuGet system is based on case-insensitive package identifiers, in various places these package identifiers form part of the path component of URIs. However, the path component of URIs is case sensitive and the simplest thing to do was simply to consistently lowercase all the URIs. Another component of the generated URIs is the package version. NuGet package version numbers are based on [Semantic Versioning](http://semver.org), however, when the system was first put together validation at this level was very spotty, as a result the version numbers were very inconsistently formatted. Sometimes a package might state its version as 1.0 other times it might say 1.0.0.0; the correct Semantic Version would be 1.0.0. Normalizing these to a correct Semantic Version format was important not just because they form part of the URI but because core logic in the system depends on predictable ordering of the various versions of a package. String transformations, like lowercase, are more involved than they should be in XSLT, however, normalizing Semantic Version numbers would take an enormous amount of effort. The good news is that we have code in .NET to handle this. (This is actually available as a package called [NuGet Versioning](http://www.nuget.org/packages/NuGet.Versioning).) So rather than attempting to solve these field level transformations in XSLT the right thing to do is call out into code.

The extension object used is [here](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/Helpers/XsltHelper.cs).

The XSLT engine must be hosted and it is the responsibility of this hosting code to create these extension objects and make them available to the XSLT engine the code to do that contained in [here](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/Helpers/Utils.cs).

The XSLT to translate the Nuspec XML can be found [here](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/xslt/nuspec.xslt).

And here is one of the specific areas the extension object is used:

    <rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
      <ng:PackageDetails>
        <xsl:variable name="path" select="concat(nuget:id, '.', obj:NormalizeVersion(nuget:version))" />
        <xsl:attribute name="rdf:about">
          <xsl:value-of select="obj:LowerCase(concat($base, $path, $extension))"/>
        </xsl:attribute>
    ...

As you can hopefully see, the game here is very much to create normalized, consistent URIs from our inconsistent historical data.



* we wanted to create absolute addresses that could be followed - we parameterized the XSLT with a baseAddress
* we wanted to create unique addresses at a fine level of granularity - we passed the address through the hierarchy of the XML extending the path with the traversal into the tree
* otherwise we were happy with the properties in the in XML just becoming the properties in the JSON
* we wanted consistency in the final JSON-LD - so we provided a context that declared all the collections so even single values became arrays


 