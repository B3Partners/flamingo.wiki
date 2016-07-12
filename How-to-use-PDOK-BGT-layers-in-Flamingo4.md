PDOK heeft niet de TMS urls gepubliceerd (wel de WMTS), maar TMS lagen zijn wel beschikbaar in de PDOK viewer dus die kunnen we ook in Flamingo gebruiken. De volgende urls zijn beschikbaar

 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtachtergrond@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtstandaard@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtlijngericht@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtomtrekgericht@EPSG:28992:16@png8
 
 zie ook: http://geodata.nationaalgeoregister.nl/tms/1.0.0/
 
Gebruik de volgende parameters om deze (bgtachtergrond) in Flamingo te laden:

|     |     |
| --- | --- |
|URL van de service: |http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtachtergrond@EPSG:28992:16@png8   |
|Protocol:           |Tiled   |
|Exceptiontype:      |InImage   |
|Service name:       |bgtachtergrond   |
|Tile size:          |256   |
|Resolutions:        |3440.64,1720.32,860.16,430.08,215.04,107.52,53.76,26.88,13.44,6.72,3.36,1.68,0.84,0.42,0.21,0.105,0.0525   |
|Tiling Protocol:    |TMS   |
|Service Bounding Box:|-285401.92,22598.08,595401.92,903401.92   |
|Coordinate Reference System:|EPSG:28992   |
|Image extension     |png8   |

![screenshot](How-to-use-PDOK-BGT-layers-in-Flamingo4.png)

NB. anders dan de WMTS biedt TMS geen feature info
