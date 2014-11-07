# Overview
While editting a feature (creating a new one, of editing an existing feature) it is sometimes hard to place the vertices at the correct location. This proposal describes a possible aid to this problem.
This problem can be augmented when there are supporting features, to which the current vertex can be snapped.
There supporting features come from a attributesource ("Attribuutbron"). Each featuretype which can be edited, can have one or more supporting attribute sources. This can be configured at the configuration page of the edit component.

# Functional changes
In the edit tool it will be possible to snap the current vertex to a supporting layer. This layer will consist of one or more attribute sources. The visualization of the supporting layer will be very basic: a color for points, lines and polygon will be configurable.
At last the supporting layer will be active from a certain zoomlevel. This is to prevent too much features in the map, which can cause the browser to work slower (or even crash). The supporting features which will be retrieved are the only ones which are in the current extent. On each extentchange the features will be retrieved and added.
The number of features will be limited to 5000 features at maximum (which will be enough to make the browser _very_ slow), but this can be influenced by setting the zoomlevel from which the features will be obtained.

# Technical changes
The changes needed for the completion of this functionality are described here.
## Affected modules
The modules which are affected by these changes are split in the viewer and viewer-admin
### Viewer

### Viewer-admin  
## Backwards compatibility
We foresee no incompatibility with older version. All the old configurations will be kept and remain functional.  

## Reference to code

# Voting history
