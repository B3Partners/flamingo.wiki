In context.xml van de viewer:
```
  <Parameter name="flamingo.edit.email.config" override="false" value="<cat>:<mailaddress>,<cat>:<mailaddress>"/>
```
In de database een tabel aanmaken met minimaal (mag meer bij komen) deze configuratie:
```
CREATE TABLE public.melding
(
    id serial,
    geom geometry,
    categorie text COLLATE pg_catalog."default",
    shouldmail boolean,
    CONSTRAINT melding_pkey PRIMARY KEY (id),
    CONSTRAINT enforce_srid_geom CHECK (st_srid(geom) = 28992),
    CONSTRAINT enforce_dims_geom CHECK (st_ndims(geom) = 2),
    CONSTRAINT enforce_geotype_geom CHECK (geometrytype(geom) = 'POINT'::text OR geom IS NULL)
)
```
In edittab bij kaartboom: configureer alle velden die geedit kunnen worden. Voor categorie moeten deze veldne overeenkomen met de waardes uit de context.xml.


