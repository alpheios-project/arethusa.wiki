# What components should the end to end workflow involve?
## Input
Where should we get the input sentence from?
XML-URI which can be input into a text field. This could later be extended to search in other services and display a list of possible sources.
## Sentence View
## Tree View
## Morphology

# Implementation Ideas



-------------------------
Quick attempt at defining a walking skeleten by @LFDM:

- Configuration Editor
  - Select which plugins should be part of the editing session
  - For a first demonstration 3 should suffice
    - _Data retriever_: Loads the initial state of the system
    - _Text Editor_: Displays the current state
    - _Morph Editor_: Displays additional info to each selected token
   - Select a view template which will be used for the editing sessions

- Editing session
  - The data retriever has no view. It only loads data from elsewhere (static json response will suffice for demonstration purposes) and seeds an initial state
  - Text Editor allows selection of tokens by click and a visual cue that something is selected. Not much more needed for now.
  - Morph editor has an injected external service, that retrieves additional data for each token (static json response is enough here as well). Displays the this info when a token is selected.

- Other implementation cues
  - First attempt by @LFDM and @lichtr managed everything through $scope. The main controller was just a parent scope for a all plugins, which therefore had access to every change that happened there. This is probably not the most flexible way to do this, as we could never view plugin information outside of the element that defines this scope (something like `ng-controller="Main Controller")
  - We might need to inject the main state into each plugin, they will be indepedent of scoping issues then and could still see every change. Angular provides several ways to do this, via module methods. What we look for is a Factory: The main state and every plugin is created by the `.factory` method as an independent object. External services that retrieve data can be created by the `.service` method. The difference between factory and service is, that services are singletons. We might arrive at a point where we want to create several plugins of the same type (show two trees with a different state for example!). They cannot be singletons in such an event. The external services on the other hand can: They do not have a state, they only communicate with backends to retrieve data.
