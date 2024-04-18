# Content Negotiation with Curl for Judaicalink

Content negotiation enables dynamic selection of resource representations based on client preferences. Judaicalink offers diverse formats like HTML, XML, JSON-LD, RDF/XML, and Turtle (TTL) to cater to varied user needs.

You can leverage `curl` to perform content negotiation by specifying the desired content format via the `Accept` header. For instance, to retrieve data in HTML format, set `Accept: text/html`. Similarly, for JSON-LD, RDF/XML, or Turtle, adjust the `Accept` header accordingly.

Below is a generic `curl` example using placeholders for the Judaicalink URL and content type:

```bash
curl -H "Accept: <desired_content_type>" https://data.judaicalink.org/data/<content_type_placeholder>/<placeholder_URL>
```

Replace `<desired_content_type>` with the specific content type (e.g., `text/html`, `application/xml`, `application/ld+json`, `application/rdf+xml`, `text/turtle`) and `<placeholder_URL>` with the target resource's identifier.

For example, to retrieve JSON-LD data for a resource identified as "example-resource", you would execute:

```bash
curl -H "Accept: application/ld+json" https://data.judaicalink.org/data/jsonld/hhkeydocs/AlfredLevy
```

To fetch the HTML representation of the same resource, the command would be:

```bash
curl -H "Accept: text/html" https://data.judaicalink.org/data/html/hhkeydocs/AlfredLevy
```

By customizing the `Accept` header, you can seamlessly negotiate content formats with Judaicalink, ensuring optimal data consumption for your application.