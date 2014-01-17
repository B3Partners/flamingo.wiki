# Searching via the url
When opening the application, one can utilize the search configuration via the url. When appending &search=<searchConfigurationId>:<term> to the url, when the application is initialized, it will start a search query. It uses the search configuration with id <searchConfigurationId> through which it tries to find <term>. 
The id <searchConfigurationId> can be found in the viewer-admin -> Layoutmanager -> configuration of the Search component. There, when you select "Gebruik alleen via url", the Id will become visible. It is not adjustable, but you can use it for referencing the correct <searchConfigId>.
All searchEntries can be used via the url.

# Solr Configuration
ToDo
