# Overview
The current search functionality enables the user to search through an ArcGIS generated geocoder and an OpenLS geocoder. To enlarge the possibilities for searching, I submit the following changes.
# Functional changes
There changes will consist of several new functionalities.
## More ways of searching
There will be more searchentries:
1. A manual list
2. Based on a featuresource (it can be configured on which attributes the query must be done)

## Active layers
At each search entry the admin can determine which layers **must** be active (if it's not active, it will be activated).
## Layout of results
Via a textfield the result of the searchaction can be determined.

## Unified searching
The goal for this functionality is to provide the admin a way to configure a searchfunctionality with only one input, but on the backend it searches through multiple datasets. Combined with this is the possibility to provide auto suggest when the users types it's search query.
## Indexing
In the viewer-admin it will be possible to manage datasets through which can be searched. Of each source (ie. WFS service, JDBC source, etc.) the admin must configure what the fields are which must be queried, and which fields are the result fields. The viewer-admin will create a index based on the configuration of the admin. This index can be updated manually or it can be configured to update automatically on a regular interval.

# Technical changes
## Affected modules
## Backwards compatibility
# Examples
# Voting history