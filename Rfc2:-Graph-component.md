# Overview
A new component will be created for creating graphs. 

# Functional changes
The viewer-admin will get a new block in the layoutmanager for dragging the graph component to the layout. There it can be configured.
The viewer will get a new button with which the graph component can be started. After a click on a feature which is configured with the graph component, a (interactive!) graph will be shown.

# Technical changes
The changes needed for the completion of this functionality are described here.
## Affected modules
The modules which are affected by these changes are split in the viewer and viewer-admin
### Viewer
1. A new component for showing the graph. 
2. A backend for retrieving the data for it's configured attribute sources
3. Hooking the new component to the get feature info event

The creation of the graph is done by the JS/CSS framework ExtJS, which we already used, so this doesn't introduce any other dependencies.

### Viewer-admin  
A new component with a configuration page. Just like any other component.

## Backwards compatibility
We foresee no incompatibility with older version. All the old configurations will be kept and remain functional.  

## Reference to code
https://github.com/B3Partners/flamingo/tree/feat/rfc2_graph-component
# Voting history
