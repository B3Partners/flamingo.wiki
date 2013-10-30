# Installation
1. Set up the viewer admin for setting up the configuration for solr
1. Drop the war in a directory (we recommend the flamingo data directory
1. Link to the war via [this | solr-tomcat.xml] xml file. 
  1. Replace the directory in which the war file resides
  1. Symlink from ${catalina.base}/conf/Catalina/localhost/solr.xml to the xml file


# FAQ
1. I get an error opening the solr url. I get the following error "HTTP Status 500 - {msg=SolrCore 'collection1' is not available due to init failure"
 1. Answer: Stop the solr webapp from the manager, Start the viewer-admin, start the solr webapp. The viewer-admin sets variables needed for solr.

# How to use
ToDo
## Adding to index
ToDo
## Configure search components
ToDo