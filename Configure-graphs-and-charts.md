# Introduction
This is tutorial how to configure the graph component, and everything needed for using it. The graph component is a component which can display data which is linked to a clickpoint in the map.

# How to configure
Here you can see how and what can be configured.

## Data
First, the graph must be fed with data. Currently, this consists of an _attribuutbron_ with a _related attribuutbron_. Let's take for example municipalities with it's related neighbourhood.  
When clicked on a municipality, you can get a graph, which shows the population of each neighbourhood.
The steps to prepare the data are:\

1. Load in the attributesource(s) (preferably JDBC, not yet tested with WFS)
1. Link the featuretypes (municipality and neighbourhoods) with relate
1. Link the "parent" featuretype (municipality) to the layer on which you want to click in the map as a feat
1. Go the the application --> "Boomstructuur met kaarten" --> the layer (you see the new attributes displayed)--> Save.
1. Go to the Layoutmanager and add the Graph component to the layout.
1. Open the configuration of the graph component, and go to the next paragraph.

## Component
### Types of graphs
# How does it work 

# What is possible

# The future
