There are a few different approaches you can take to adding support for a new Morphology engine to Arethusa.

##As a new remote engine for the Tufts Morphology Service

The [Tufts Morphology Service](http://sites.tufts.edu/perseusupdates/2012/11/01/morphology-service-beta/) integration with Arethusa is implemented through the [BSPMorphRetriever](https://github.com/alpheios-project/arethusa/blob/master/app/js/arethusa.morph/bsp_morph_retriever.js) plugin.  The Tufts Morphology Service is designed to be able to aggregate access to multiple morphology engines under a [common interface](https://wikihub.berkeley.edu/display/pbamboo/Morphological+Analysis+Service+Contract+Description+-+v1.1.1). The BSPMorphRetriever knows how to interact with the Morphology Service API by sending it a word to parse and translating the response into annotations on tokens.

Given a pre-existing morphological parser (or "engine"), you will first need to implement a mapping of your engine's output to the [Alpheios lexicon schema](https://wikihub.berkeley.edu/download/attachments/72418204/lexicon.xsd?version=1&modificationDate=1363823049216&api=v2). This mapping can either be done in your engine code, or you can write it as a Java plugin wrapper addition to the morphology service.  The former is probably the easiest approach as you can work purely with your own code and not need to know anything about the implementation of the Morphology Service.

Once you've implemented the mapping of the output to the Alpheios schema, if your engine is already available as a web service, then you can request that it be added as a remote engine to the Tufts Morphology service, after which it will be automatically available for use with Arethusa. You can submit this request as an issue to either of the [Arethusa](https://github.com/alpheios-project/arethusa/issues) or the [Perseids](https://github.com/perseids-project/perseids_docs/issues) GitHub issue trackers. 

If your engine is only available as a local executable, then you can either write a light web service wrapper on it yourself, or you may want to reuse the [Apache mod_perl wrapper](https://github.com/PerseusDL/morpheus-wrapper) we have written for Morpheus.  Alternatively, if it's a native Java engine, you could add it as a separate plugin to the Morphology service.  The light web service API wrapper is the simpler approach.

Once the engine is available in the Morphology Service, triggering its use in Arethusa will also require some Arethusa configuration changes:

  1. a new morphological attributes file which describes how the morphological data returned by the morphology engine should be mapped to the treebank postag attribute for your language. See the [example for latin](https://github.com/alpheios-project/arethusa-configs/blob/master/configs/arethusa.morph/lat_attributes.json).
      1. this [issue](https://github.com/perseids-project/perseids_docs/issues/237) contains some additional information on working with these attribute files.
  1. a new config file which links the attributes to the morphology engine, defined as a new named resource. See the [example for latin](https://github.com/alpheios-project/arethusa-configs/blob/master/configs/aldt2lat.json) 
  1. a new route with the name of the engine added to the [resources.json](https://github.com/alpheios-project/arethusa/blob/master/app/static/configs/resources/perseids.json) config file.

## As a separate web service offering the same API as the Tufts Morphology Service.

If you rather keep your morphological engine deployed as a separate service, but want to reuse the BSPMorphRetriever in Arethusa, you can just write your own implementation of the [Morphology Service API](https://wikihub.berkeley.edu/display/pbamboo/Morphological+Analysis+Service+Contract+Description+-+v1.1.1) for your service. This requires essentially the same steps as described above, with the additional requirement that you implement the request and response API in addition to the mapping of the morphological data to the Alpheios schema.

The Arethusa configuration steps to use your engine are the same as for the above option, the only difference being that the base route to the engine will be a different path than that of the Perseids' hosted service.

## A new Retriever Plugin for Arethusa
If you don't want to map your morphological output to the Alpheios schema, or to implement the Morphology Service API, you can write a new morphological retriever for Arethusa.  See [Getting Started with Developing for Arethusa](https://github.com/alpheios-project/arethusa/wiki/Getting-Started-Developing-with-Arethusa) for more information on how to develop a new plugin for Arethusa.

# Related Documentation
[Morphology Service Setup](https://github.com/perseids-project/perseids_docs/wiki/Morphology-Service-Setup)


 

