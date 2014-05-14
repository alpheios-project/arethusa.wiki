First some comments on RESTful APIs and routes:

I think all retrieval/storage should follow RESTful/clean url design principles, and avoid params as much as possible. Similarly, the assumption should be that back-end services themselves will be providing URLs that adhere to these principles.  (That's not to say that Perseids does this fully currently, but if we're designing from scratch we should design right...)

So, we should have configuration settings for back-end services that correspond to HTTP

GET

POST

PUT

PATCH

and possibly

HEAD

DELETE

And information about resources related to the requested resource should be supplied by the back-end service in link tags.

Second, configuration must be both at the plugin and the document level and it might make sense to separate these out.  Particularly because I think back-end services might use pre-configured templates for app config, but then need to specify per-document config for things like additional services, tag sets, etc.

Also, some subsets of the configuration, such as named tag sets, might themselves be templated (this may be just another way of stating the above though). Ultimately I think we want a system that can support cascading configuration templates.

For concrete use cases, we can look at what we currently support with 2 separate editor integrations in Perseids: the Treebank Editor and the OA Annotation Editor. 

### Use Case 1 :  Treebank Editor / Perseids Integration (Existing implementation)

Perseids is configured with 2 separate urls to the treebank editor:

* an edit mode url
* a read-only mode url

These urls have placeholders for document identifier, sentence identifier and max number of sentences.  The Perseids UI completes these links at runtime to provide the user with per-document, per-sentence links to the treebank editor.

On its side, Alpheios is configured with templated URLS and meta tags, into which the query params get inserted upon initialization of the page.  These configuration settings tell the app:

* url to GET info about the document including:
   * the treebank config file
   * the total number of sentences in the document
   * the language of the text in the treebank document
   * the text direction of the text in the treebank document
* url to GET the sentence itself (note that this is a _partial_ get of a document stored in Perseids
* url to POST a save of the sentence (note that this should be a PATCH)
* url to POST to return to the Perseids UI
* the name of the cookie containing the CSRF token for the Perseids session
* the name of the http header for the CSRF token for the Perseids session
* the max number of sentences available for navigation
* the mode of the editor (read-only or edit)

Note that, of this information, everything supplied in the info output is document-specific.

### Use Case  2 : Annotation Editor / Perseids Integration (Existing Implementation)

Perseids is configured with 2 separate urls to the annotation editor:

* an edit mode url
* a read-only mode url

These urls have placeholders for document identifier and annotation uri (the annotation is contained within the document, just as a sentence is within the treebank document).  The Perseids UI completes these links at runtime to provide the user with per-document, per-annotation links to the annotation editor.

On its side, the Annotation Editor is configured with templated URLS and meta tags, into which the query params get inserted upon initialization of the page.  These configuration settings tell the app:

* url to GET info about the document including:
   * the ontology for the oa:isMotivatedBy field
   * the tokenizer services for tokenizing the document referenced in annotation targets and bodies
   * path to XSLT files for transformation of tokenization output
   * cts services for getting information about available annotation body resources 
   * links to other operations available within Perseids on the target of the annotation
* url to GET the annotation itself (note that this is a _partial_ get of a document stored in Perseids )
* url to POST a save of the annotation (note that this should be a PATCH)
* url to POST to insert a new annotation into the document
* url to POST to return to the Perseids UI
* the name of the cookie containing the CSRF token for the Perseids session
* the name of the http header for the CSRF token for the Perseids session
* the mode of the editor (read-only or edit)

Note that, of this information, everything supplied in the info output is document-specific.


So, let's think about what these look might look like in a Perseids/Arethusa integration

### Use Case 1b: Arethusa/Perseids Treebank Editor Integration



### Other Comments
What is being kept/managed on the Perseids side:

- annotation documents
- configuration files
- annotation templates
- gold standards


