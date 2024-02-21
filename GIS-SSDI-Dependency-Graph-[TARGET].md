## Data preparation

```mermaid
  flowchart TD;
    in1{{Shapefile}}
    in2{{GeoJSON}}
    in3{{GeoTIFF}}
    in4{{ArcGRID}}
    edit1(Edit and Assign Metadata)
    extract1(Extract metadata into XML and preview.jpg)
    package1(Package source data, metadata, and preview.jpg for accessioning)

    subgraph Input
      direction TB
        in1-->edit1
        in2-->edit1
        in3-->edit1
        in4-->edit1
        edit1-->extract1
        extract1-->package1
    end
```

## GIS Assembly workflow

```mermaid
flowchart TD;
    extractiso1(Extract ISO19139)
    iso1out[Generate: LAYER-iso19139.xml]
    extractiso2(Extract ISO19110)
    isvector{Vector?}
    iso2out[Generate: LAYER-iso19110.xml]
    skipiso2[SKIP]
    extractfgdc(Extract FGDC)
    fgdcout[Generate: LAYER-fgdc.xml]
    convertISO(Convert geographic.iso13139 to MODS)
    convertMODS(Convert MODS into Cocina descriptive metadata)

    subgraph GIS_Assembly
      subgraph extract-metadata
        subgraph extract-iso19139
          direction TB
            extractiso1-->iso1out
        end
        subgraph extract-iso19110
          direction TB
            extractiso2-->isvector
            isvector-->|Yes| iso2out
            isvector-->|No| skipiso2
        end
        subgraph extract-fgdc
          direction TB
            extractfgdc-->fgdcout
        end
      end
      subgraph generate-geo-metadata
        direction TB
          popCocinaGeo[Copy LAYER-iso19139.xml and LAYER-iso19110.xml into Cocina geographic.iso13139]
      end
      subgraph generate-mods
        direction TB
          convertISO-->convertMODS
      end
      subgraph assign-placenames
        direction TB
          place(For each subject of place: Lookup geonames URI and add to subject)
      end
      subgraph package-data
        direction TB
          files-to-zip(Find all files for the source layer and extracted XML files)
          compress(Zip all found files into content/data.zip)
    
          files-to-zip-->compress
      end
      subgraph normalize-data
        direction TB
          extractForNormalize(Extract content/data.zip to tmpdir/normalize_DRUID)
          createTmp(Create temporary EPSG_4326 directory)
          inputFormat{Vector or Raster?}
          removeExisting(Remove any existing content/data_EPSG_4326.zip)
          zip(Zip normalized data into content/data_EPSG_4326.zip)
          copyISO(Copy ISO metadata XML files into content directory)
          removeTmp(Remove the temp EPSG_4326 directory)
          removeOutput(Remove the temp EPSG_4326 directory - Bug?)
          subgraph normalize-vector
            direction TB
              reproject(Reproject Shapefile or GeoJSON to EPSG:4326)
              project(Read WKT into project file)
              reproject-->project
          end
          subgraph normalize-raster
            direction TB
              epsg4326-projection{Has existing EPSG_4326 Projection}
              compressOnly(Compress existing projection)
              reProjectAndCompress(Reproject to EPSG_4326 and compress)
              eightBit{8-Bit?}
              addAlphaChannel(Add Alpha Channel to projection)
              epsg4326-projection-->|Yes| compressOnly
              epsg4326-projection-->|No| reProjectAndCompress
              compressOnly-->eightBit
              reProjectAndCompress-->eightBit
              eightBit-->|Yes| convertRgb(Convert to RGB)
              eightBit-->|No| addAlphaChannel
              convertRgb-->addAlphaChannel
              addAlphaChannel-->computeStats(Compute statistics)
          end
          extractForNormalize-->createTmp
          createTmp-->inputFormat
          inputFormat-->|Vector| normalize-vector
          inputFormat-->|Raster| normalize-raster
          normalize-vector-->removeExisting
          normalize-raster-->removeExisting
          removeExisting-->zip
          zip-->copyISO
          copyISO-->removeTmp
          removeTmp-->removeOutput
      end
      subgraph extract-boundingbox
        direction TB
          createBoundingBoxTmp(Create `extractboundingbox` tmp directory for druid)
          unzipToTmp(Unzip _content/data_EPSG_4326.zip_ to extractboundingbox temp directory)
          createBoundingBoxTmp-->unzipToTmp
          unzipToTmp-->determine-extent
          determine-extent-->check-extent
          check-extent-->add_extent_to_geographic_subject
          add_extent_to_geographic_subject-->add_extent_to_project_form
          add_extent_to_project_form-->remove-temp-dir
      end
      subgraph generate-structural
        direction TB
      end
      subgraph finish-gis-assembly
        direction TB
      end
      extract-iso19139-->generate-geo-metadata
      extract-iso19110-->generate-geo-metadata
      generate-geo-metadata-->generate-mods
      extract-fgdc-->|fgdc.xml|package-data
      generate-mods-->assign-placenames
      assign-placenames-->package-data
      package-data-->normalize-data
      normalize-data-->extract-boundingbox
      extract-boundingbox-->generate-structural
      generate-structural-->finish-gis-assembly
    end
```

## GIS Delivery workflow

```mermaid
    subgraph GIS_Delivery
      direction TB
        subgraph load-raster
          direction TB
            isRaster{Is cocina_object.mediaType image/tiff}
            unzipNormalized(Extract derivative 4326 normalized content)
            rsync1(rsync tiff image to geohydra server)
            rsync2(rsync tif.aux.xml to geohydra server)
            skipIt(SKIP)
            isRaster-->|Yes| unzipNormalized
            isRaster-->|No| skipIt
            unzipNormalized-->rsync1
            rsync1-->rsync2
        end
        subgraph load-vector
          direction TB
            isVector{Is cocina_object.mediaType a Shapefile or GeoJSON}
            unzipNormalizedV(Extract derivative 4326 normalized content)
            shp2pgsql(Run shp2pgsql on input file)
            load(Use psql to load data into PostGIS)
            skipItV(SKIP)
            isVector-->|Yes| unzipNormalizedV
            isVector-->|No| skipItV
            unzipNormalizedV-->shp2pgsql
            shp2pgsql-->load
        end
        load-raster-->load-vector
        load-vector-->load-geoserver
        load-geoserver-->reset-geowebcache
        reset-geowebcache-->finish-gis-delivery-workflow
        finish-gis-delivery-workflow-->reload-geoserver
        reload-geoserver-->start-accession-workflow
        start-accession-workflow
    end
```