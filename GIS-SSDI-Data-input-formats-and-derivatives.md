# Vector
## Shapefile
### Data
**Resource (1):** object
**Label:** Data
|file name|type|role|publish|shelve|preserve|notes|
|-|-|-|-|-|-|-|
|layer.shp|application/vnd.shp|Master|✓|✓|✓|geometry for shapefile, required|
|layer.shx|application/vnd.shx|Master|✓|✓|✓|offsets for shapefile, required|
|layer.dbf|application/vnd.dbf|Master|✓|✓|✓|feature table for shapefile, required|
|layer.sbn|binary|Master|✓|✓|✓|spatial index, optional|
|layer.sbx|binary|Master|✓|✓|✓|spatial index, optional|
|layer.prj|text/plain|Master|✓|✓|✓|defines projection, optional|
|layer.cpg|text/plain|Master|✓|✓|✓|defines encoding, optional|
### Normalized Data
**Resource (2):** object
**Label:** Normalized Data
|file name|type|role|publish|shelve|preserve|notes|
|-|-|-|-|-|-|-|
|layer_EPSG_4326.shp|application/vnd.shp|Derivative|✓|✓||reprojected layer.shp|
|layer_EPSG_4326.shx|application/vnd.shx|Derivative|✓|✓||reprojected layer.shx|
|layer_EPSG_4326.dbf|application/vnd.dbf|Derivative|✓|✓||reprojected layer.dbf|
|layer_EPSG_4326.prj|text/plain|Derivative|✓|✓||reprojected layer.prj|
### Metadata
**Resource (3):** object
**Label:** Metadata
|file name|type|role|publish|shelve|preserve|notes|
|-|-|-|-|-|-|-|
|layer.shp.xml|application/xml|Master|✓|✓|✓|metadata in ESRI ArcCatalog format|
|layer-iso19139.xml|application/xml|Derivative|✓|✓||metadata in ISO 19139 format|
|layer-iso19110.xml|application/xml|Derivative|✓|✓||feature table in ISO 19110 format|
|layer-fgdc.xml|application/xml|Derivative|✓|✓||metadata in FGDC format|
### Preview
**Resource (4):** preview
**Label:** Preview
|file name|type|role|publish|shelve|preserve|notes|
|-|-|-|-|-|-|-|
|prevew.jpg|image/jpeg|Master|✓|✓|✓|can generate automatically|
