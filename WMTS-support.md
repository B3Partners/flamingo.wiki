# Functional design
In the viewer-admin, it will be possible to register a service with the WMTS protocol, just like a WMS, TMS or ArcGIS REST service.
On the page "Services en kaartlagen", you select the protocol "Tiled", and the tiling protocol "WMTS". The field "URL van de service" should contain a GetCapabilities URL. The rest of the fields are self explanatory, or used in other service types.
Flamingo will read the capabilities document, and interpret it. Flamingo will figure out which layers there are, which matrices there are, and how these are connected.
The user will only see the layers. These can be used in the same way as any other layers from other types of services.

The viewer will be be expanded to use WMTS services. 

# Technical design
