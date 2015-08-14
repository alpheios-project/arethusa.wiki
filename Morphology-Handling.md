The morph plugin can be configured with multiple retrievers.

The conf setting for this is `plugins.morph.retrivers` which contains object keyed by the factory name of the individual retrievers.  Currently the only external retriever we have deployed this with is the `BspMorphRetriever` which knows how to retrieve and parse data from the [Tufts Morphology Service](http://sites.tufts.edu/perseusupdates/2012/11/01/morphology-service-beta/).

In addition to the configured morph retrievers, the morph plugin also adds a `localStorage` retriever which retrieves and (when operating as a persister) stores data to the browser's local storage service. This behavior is enabled or disabled via the `morph.localStorage` setting, which is now user configurable.

Eventually we would like to add one or more `remoteStorage` persisters/retrievers, so that a user's morphology data can be aggregated with other users of Arethusa and also be directly used to improve the results of the automated morphology services.  

Upon configuration, the morph plugin seeds the initial analyses for the tokens from the state object, which has been populated by the main application's document retriever(s). The morph configure function first calls `morph.seedAnalyses` to create a new `morph.Forms` object for each token in state, keyed by the internal token id, to the morph plugin's `analyses` object, with the flag `analyzed` set to false. It then calls  `morphLoadInitalAnalysis` (sic) which in turn calls `morph.loadToken` for each token. `morph.loadToken` first calls `morph.getAnalysisFromState` which iterates through these newly initialized analysis objects in the morph plugin's state, and looks for any analysis objects stored for that token in the main application state. These latter are what will have been populated by the application's document retriever(s).  If one is found, it is added to the morph plugin's analysis object for the token,and given the origin 'document'. (The behavior of retrieving from the state can be disabled by setting `morph.noRetrieval=all` in the configuration. 

After the initial analyses are loaded, `morph.loadToken` calls `morph.getExternalAnalyses` to find any additional possible analyses for the token (unless this feature has been disabled via the `morph.noRetrieval` setting).

`morph.getExternalAnalyses` iterates through each of the configured retrievers for the morph plug (both remote and the local storage retriever) and adds any analyses provided by those retrievers to the morph plugin's analysis object, first merging duplicate data from the loaded document with the retriever data via the `morph.mergeDuplicateForms` method. `morph.mergeDuplicateForms` may extend the original form added from the document with additional data.  `morph.makeUnique` dedupes the duplicate forms on lemma and postag. 

The morph plugin also adds a handler to list to state's `tokenAdded` event, to listen for new tokens added to the loaded document. This adds a new `morph.Forms` object, keyed by the internal token id, to the morph plugin's `analyses` object, with the flag `analyzed` set to false. The `morph.loadToken` method is then called to kick off the population of the morphology for the token.

The diagram below shows how the interactions of `origin` of a morphological form with different retrievers or user actions cause changes of this value.


![Morph origin](https://cloud.githubusercontent.com/assets/2123396/9270956/194ba358-4276-11e5-93c5-f3d0600615dc.jpg)


