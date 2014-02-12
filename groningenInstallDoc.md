Installatie SOLR

1. Uitgevoerde stappen

Screenshot
Uitgevoerde handelingen

Aanmaken van de Flamingo folder waar SOLR geplaatst gaat worden.

Nb. SOLR is een 3th party component en het heeft de voorkeur (op 11-02-2014) om deze in een aparte folder te plaatsen

De folder die is aangemaakt is D:\Flamingo_data

Deploy eventueel de nieuwe Viewer en Viewer-Admin en start deze

Download SOLR van 

https://github.com/flamingo-geocms/flamingo/releases

Plaats SOLR.war in de data folder

D:\Flamingo_data

Maak een bestand SOLR.xml met de volgende configuratie

<Context docBase="D:\Flamingo_data\solr.war" debug="0" crossContext="true">

Plaats SOLR.xml in de data folder

D:\Flamingo_data

Stop Tomcat en controleer de aanwezigheid van een parameter in de server.xml

Locatie bestand 
C:\Program Files\Apache Software Foundation\Tomcat 7.0\conf\server.xml

Zoek de ‘Tag’ Host en controleer de waarde copyXML op aanwezigheid

<Host name="localhost"  copyXML="true" appBase="webapps" unpackWARs="true" autoDeploy="true">

Start Tomcat

Door bovenstaande instelling worden (bij opstarten van tomcat) de volgende bestanden gekopieerd (indien nog niet aanwezig)

viewer.xml 
viewer-admin.xml

naar

C:\Program Files\Apache Software Foundation\Tomcat 7.0\conf\Catalina\localhost

Open het bestand viewer.xml

Voeg voor het sluiten van de 'context' de volgende parameters toe

<Parameter name="flamingo.data.dir" value="D:\Flamingo_data" override="false"/>
<Parameter name="flamingo.solr.url" value="http://kaarten.provinciegroningen.nl/solr/" override="false"/>
<Parameter name="flamingo.solr.schedule" value="0 1 * ? * *" override="false"/>
<Parameter name="flamingo.solr.setup" value="false" override="false"/>

Sla het bestand op en sluit deze

Open het bestand viewer-admin.xml

Voeg voor het sluiten van de 'context' de volgende parameters toe

<Parameter name="flamingo.data.dir" value="D:\Flamingo_data" override="false"/>
<Parameter name="flamingo.solr.url" value="http://kaarten.provinciegroningen.nl/solr/" override="false"/>
<Parameter name="flamingo.solr.schedule" value="0 1 * ? * *" override="false"/>
<Parameter name="flamingo.solr.setup" value="true" override="false"/>

Sla het bestand op en sluit deze
!!Let op!! 
In het screenshot staat de waarde <Parameter name="flamingo.solr.setup" value="true" override="false"/> van value op false….dit bleek incorrect en moet true zijn zoals hierboven vermeld! 

Start Tomcat

Als de viewer en viewer-admin zijn opgestart, kopieer je de solr.xml van D:\Flamingo_data naar C:\Program Files\Apache Software Foundation\Tomcat 7.0\conf\catalina\localhost  


Controleer de werking van solr via http://kaarten.provinciegroningen.nl/solr


Als Tomcat wordt herstart moet dan moet als laatste SOLR nog herstart worden om aan te kunnen sluiten bij een werkende viewer-admin

SOLR herstarten kan via de tomcat manager op 
http://kaarten.provinciegroningen.nl/manager







