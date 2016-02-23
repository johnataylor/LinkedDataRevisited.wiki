_Describe the translation of the NuGet nuspec XML into the JSON-LD that is delivered to the client_

challenges:
* namespace were a mess - first step to normalize
* we wanted lower-case URIs - lower casing in XSLT is silly - so we used an extension in code with [Extension Objects](https://msdn.microsoft.com/en-us/library/tf741884%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396)
* we wanted normalized [Semantic Versioning](http://semver.org/) - again we used code because we had a .NET package
* we wanted to create absolute addresses that could be followed - we parameterized with a baseAddress
* we wanted to create unique addresses at a fine level of granularity - we passed the address through the hierarchy of the XML extending the path with the traversal into the tree
* otherwise we were happy with the properties in the in XML just becoming the properties in the JSON
* we wanted consistency in the final JSON-LD - so we provided a context that declared all the collections so even single values became arrays


 