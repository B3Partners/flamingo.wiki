# Searching via the url
When opening the application, one can utilize the search configuration via the url. When appending &search=<searchConfigurationId>:<term> to the url, when the application is initialized, it will start a search query. It uses the search configuration with id <searchConfigurationId> through which it tries to find <term>. 
The id <searchConfigurationId> can be found in the viewer-admin -> Layoutmanager -> configuration of the Search component. There, below "Gebruik alleen via url", the Id is visible. It is not adjustable, but you can use it for referencing the correct <searchConfigId>.
All searchEntries can be used via the url.

Voorbeeld: http://klantx.b3p.nl/viewer/app/Bedrijventerreinen/v1?search=search2:170272

# Solr Configuration
ToDo
