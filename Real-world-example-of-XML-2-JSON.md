Following the basic idea described in [JSON 2 XML](/johnataylor/LinkedDataRevisited/wiki/XML-2-JSON) lets look at a real world example.

## Recap of Our Approach

First a quick recap on the approach: rather than trying to translate the constructs of XML into the constructs of JSON directly instead we are going to focus our efforts on simply labeling _consistently_ the concepts or entities we find in our XML with URIs. Having done that everything else falls into place with little or no effort.

## The Scenario

NuGet is a package management system for the .NET framework. [nuget.org](http://nuget.org) is a package repository and provides a series of endpoints that provide metadata about the packages in the repository. For future flexibility in the client implementation(s) the decision was made to serve this metadata up as JSON. However this metadata is largely derived from an XML file, called the "nuspec", contained in every package. So at the heart of the implementation on the server is a translation between XML and JSON.

## Normalization Steps Within the XML World

When this new metadata endpoint was implemented there was already a substantial number of packages in the system. But as anyone who has had to deal with legacy data knows, there are always some surprises when we start to dig into the problem. Here it appeared the developers who had originally put the old system together had just missed the point on XML namespaces, in fact, they had managed to change the namespace in the XML for every release of the client tools and by the time work was started on the new metadata endpoints there had been quite a number of releases.

So the first step here is rather unusual: we are simply going to preprocess all the XML and normalize the namespaces. In this particular case this is a safe thing to do because we understand the limited context: in this particular scenario we know that properties of the same local-name but residing in different namespaces were actually intended to be the same property, so all we need to do is visit every node in the XML and replace the namespace with the one we want. The XSLT to perform this is a very direct expression of exactly this:

    <?xml version="1.0" encoding="utf-8" ?>
    <xsl:stylesheet 
      xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
      version="1.0">
      <xsl:template match="*">
        <xsl:element name="{local-name()}" namespace="http://schemas.microsoft.com/packaging/2012/06/nuspec.xsd">
          <xsl:for-each select="@*">
            <xsl:copy-of select="."/>
          </xsl:for-each>
          <xsl:apply-templates select="node()"/>
        </xsl:element>
      </xsl:template>  
    </xsl:stylesheet>

Perhaps we should have parametrized this with the namespace we normalizing to, in which case we would have had a generic solution, as it is, it was simple and worked for our scenario. This is currently running in the NuGet service and the file is [normalizeNuspecNamespace.xslt](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/xslt/normalizeNuspecNamespace.xslt)

This experience was very illustrative, although its highly unlikely that you will come across a confusion exactly like this, you should expect to come across _something_ odd when you are dealing with historical data.

## A Few Extensions can be Very Useful

While XSLT is very good at dealing with the higher level structural transformation it can become a little awkward at dealing with individual fields. Regular imperative code is a far better tool. As it happened the implementation of XSLT used here allowed for adding extensions in code.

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

Hopefully it is clear that the aim here is to create normalized, consistent URIs from our sometimes inconsistent historical data.

## URI Fragments for URIs within the Immediate Physical Document

We wanted to create absolute addresses that could be followed but when we wrote the XSLT we weren't exactly sure what that exact address would be so we parameterized the XSLT with a base address from which we constructed the URIs we were generating we also passed in a file extension. These are constant with values something like "http://api.nuget.org/v3" and ".json" for $base and $extension respectfully. More interesting is the use of URI fragments.  

The JSON created with this XSLT represents a single physical document. The actual physical address of that document is the @id of the root object. This was a simplification and allows us to walk through all the data by clicking on links simply using a browser and a plugin that understands JSON documents. Consistent with this physical arrangement of the data we made all the URIs we generate for the various subordinate structures use fragments. In the JSON-LD model this are valid different URIs even if in the physical model of the Web they link back to the same document, in fact, that is exactly what we wanted. The challenge then became one of creating unique (and repeatable) URIs for the subordinate structures in the metadata that describes a package. This is done in the XSLT by appending to a $fragment variable as the recursive decent into the XML is done. In other words we create paths that correspond to the hierarchical nature of the XML and then we make those paths the fragment of the root node's URI. Actually simpler than it sounds. And when we need to disambiguate between children we managed to find a value in the XML that we could include in the fragment path.

The following snippet from the nuspec XSLT is illustrative of this approach:

    <xsl:template match="nuget:group">
      <xsl:param name="path" />
      <xsl:param name="parent_fragment" />
      <ng:dependencyGroup>
        <ng:PackageDependencyGroup>
          <xsl:variable name="fragment">
            <xsl:choose>
              <xsl:when test="@targetFramework">
                <xsl:value-of select="concat($parent_fragment, '/', @targetFramework)"/>
              </xsl:when>
              <xsl:when test="@name">
                <xsl:value-of select="concat($parent_fragment, '/', @name)"/>
              </xsl:when>
              <xsl:otherwise>
                <xsl:value-of select="$parent_fragment"/>
              </xsl:otherwise>
            </xsl:choose>
          </xsl:variable>
          <xsl:attribute name="rdf:about">
            <xsl:value-of select="obj:LowerCase(concat($base, $path, $extension, $fragment))"/>
          </xsl:attribute>
    ...

Again most of the work we are doing is manufacturing URIs to label the concepts we care about in our data.

## Is There an Even More Generic Approach?

Looking back over this its tempting to ask is there an even more generic solution than we have? First we should say that we weren't actually trying to take a generic approach; we were just trying to solve a specific problem with a simple solution using the technology we had available to us.

Anyhow, what we have feels pretty generic already, after all we only have to edit an XML document (the XSLT) if the structure should change. But still we have to edit the XSLT and maybe we have to write some more extensions.

Another approach we considered but didn't have time to experiment with was having a much more generic XSLT - in fact one not dissimilar to the namespace-normalizing one above - and then having an extension that acts as the URI factory involved for every element. That might turn out significantly more generic? In such an approach, perhaps, we could then have some rules execute in the extension to create the actual URI: after all we've said the main goal here is to stamp URIs onto entities in the XML. Anyhow, enough brain-storming! There are many way to get the job done, some more generic than others.

## Otherwise Just Copy the Properties Across

Otherwise we were happy with the properties in the in XML just becoming the properties in the JSON. This is basically how the book example worked too. So as a default, basically take the namespace+name of the XML element and make that the namespace+name of the corresponding JSON-LD property.

## Make Sure the JSON You Generate is Always Consistent

Finally we wanted consistency in the structure of the JSON we created. Unlike JSON and most modern programming languages, RDF doesn't have a very effective first class notion of collections. JSON-LD is a true RDF serialization, however, it does a little extra work to overcome this incompatibility. By default if a property in the RDF data set has just a single value the JSON-LD framed format will be a property on an object in the JSON. However, if there happened to be two or more values associated with that property (aka predicate) name then the JSON-LD processor would have given us an array in the JSON. Flipping between an object property with a simple value and an object property with an array would be very annoying to any JavaScript programmer who happened to be trying to work with this data. The solution is to always force the data into an array whatever the count of values. This is done in the @context. So along with declaring the namespaces and some types we also declare that a property will also be a container. Having done that the property will always be rendered as an array. The context we used is [here](https://github.com/NuGet/NuGet.Services.Metadata/blob/master/src/Catalog/context/PackageDetails.json).

## Note this XSLT Currently Doesn't Run in The Transformation Service

Note the XSLT we have been discussing here won't actually run in the transformation service because it requires certain parameters to be set by the host, not least of which is the extension. The solution might be to develop a set of extensions the transformation service always understands and make available to every XSLT; even despite being created for the specific purpose of translating nuspec XML the functions themselves look pretty generic.


 