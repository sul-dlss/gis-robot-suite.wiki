```mermaid
sequenceDiagram
    Depositor->>Accessioner: Source data
    Note over Depositor,Accessioner: One of Shapefile, GeoJSON, GeoTIFF, ArcGIS
    Accessioner->>Scripts: Prepare metadata
    Scripts->>Package: Prepare data package
```