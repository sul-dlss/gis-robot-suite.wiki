```mermaid
flowchart TD;
    in1(Shapefile)
    in2(GeoJSON)
    in3(GeoTIFF)
    in4(ArcGRID)
    edit1(Edit and Assign Metadata)
    extract1(Extract metadata into XML and preview.jpg)
    package1(Package source data, metadata, and preview.jpg for accessioning)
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
    assignPlace(For each subject of type place, lookup up the geonames URI in gazatter.csv)

    subgraph Input
      direction TB
        in1-->edit1
        in2-->edit1
        in3-->edit1
        in4-->edit1
        edit1-->extract1
        extract1-->package1
    end
    subgraph GIS_Assembly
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
      subgraph generate-geo-metadata
        direction TB
          popCocinaGeo[Copy LAYER-iso19139.xml and LAYER-iso19110.xml into Cocina geographic.iso13139]
      end
      subgraph generate-mods
        direction TB
          convertISO-->convertMODS
      end
      subgragh assign-placenames
        direction TB
          assignPlace(For each subject of type place, lookup up the geonames URI in gazatter.csv)
      end
      extract-iso19139-->generate-geo-metadata
      extract-iso19110-->generate-geo-metadata
      generate-geo-metadata-->generate-mods
      extract-fgdc-->package-data
      generate-mods-->assign-placenames
      assign-placenames-->package-data
      package-data-->normalize-data
      normalize-data-->extract-boundingbox
      extract-boundingbox-->generate-structural
      generate-structural-->finish-gis-assembly
    end
    subgraph GIS_Delivery
      direction TB
          load-raster-->load-vector
          load-vector-->load-geoserver
          load-geoserver-->reset-geowebcache
          reset-geowebcache-->finish-gis-delivery-workflow
          finish-gis-delivery-workflow-->reload-geoserver
          reload-geoserver-->start-accession-workflow
          start-accession-workflow
    end

    Input-->GIS_Assembly
    GIS_Assembly-->GIS_Delivery
```