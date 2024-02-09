```mermaid
flowchart TD;
    in1(Shapefile)
    in2(GeoJSON)
    in3(GeoTIFF)
    in4(ArcGRID)
    edit1(Edit and Assign Metadata)

    in1-->edit1;
    in2-->edit1;
    in3-->edit1;
    in4-->edit1;
```