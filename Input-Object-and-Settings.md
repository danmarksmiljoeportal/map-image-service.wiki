# Input Object and Settings
The MapImage Service accepts a range of input settings to configure the map image output. These settings are organized into several objects, each defining specific attributes, types, and default values. The general input object, along with its nested structures for additional layers and geometries, allows for a high level of customization and precision in map image generation.

# General Input Settings
The MapImage Service accepts a range of input settings to configure the map image output. Below are descriptions for each attribute in the input objects, including their types, default values, and any necessary validation.

### General Input Settings
| **Name**              | **Type**         | **Description**                                                                                                      | **Required** | **Default**     |
|-----------------------|------------------|----------------------------------------------------------------------------------------------------------------------|--------------|------------------|
| Height                | Int              | Image height in pixels                                                                                              | No           | 500px            |
| Width                 | Int              | Image width in pixels                                                                                               | No           | 800px            |
| MapType               | Enum             | Background layer type for map (Classic, Dimmed, Orto)                                                             | No           | Classic          |
| MinZoomLevel          | Int              | Minimum area size in meters based on width or height                                                               | No           | 1000 meters      |
| Padding               | Percentage       | Minimum padding between shapes and image border, ignored if no polygons present                                      | No           | 20%              |
| AdditionalLayers      | Array            | Array of AdditionalLayer objects defining extra layers                                                             | No           | []               |
| GeometryLayers        | Array            | Array of GeometryLayer objects defining geometries                                                                  | No           | []               |
| NorthIndicator        | String           | Position of the north indicator (None, TopLeft, BottomLeft, TopRight, BottomRight)                                 | No           | None             |
| LegendBox             | String           | Position of the legend box (None, TopLeft, BottomLeft, TopRight, BottomRight)                                      | No           | None             |
| ScaleBar              | String           | Position of the scale bar (None, TopLeft, BottomLeft, TopRight, BottomRight)                                      | No           | None             |
| ByPassGisValidation   | Boolean          | Option to bypass GIS validation                                                                                     | No           | False            |
| Offset                | Array<Int>      | Offset values for the viewport, with X and Y offsets                                                               | No           | []               |

### AdditionalLayer Settings (Per Layer)
| **Name**          | **Type**     | **Description**                                                                                                      | **Required** | **Default**   |
|-------------------|--------------|----------------------------------------------------------------------------------------------------------------------|--------------|----------------|
| Endpoint          | String       | URL endpoint for additional layers displayed on the background map. Must contain `service=xxx` query parameter.    | Yes          | Required       |
| Name              | String       | Name of the additional layer displayed on the map.                                                                 | Yes          | None           |
| Namespace         | String       | Namespace of the layer name.                                                                                       | Yes          | None           |
| Order             | Int          | Display order for layers on the map.                                                                                | No           | 1              |
| Transparency      | Percentage   | Transparency setting for the layer.                                                                                 | No           | 50%            |
| IncludedLegend    | Boolean      | When true, the layer legend is included in the legend box (for WMS and WMTS layers only).                          | No           | False          |
| Color             | String       | Hex color value for features in WFS layers.                                                                        | No           | #ff0000        |

### GeometryLayer Settings (Per Layer)
| **Name**          | **Type**     | **Description**                                                                                                      | **Required** | **Default**   |
|-------------------|--------------|----------------------------------------------------------------------------------------------------------------------|--------------|----------------|
| Geometries        | Array        | List of shapes defined by `Geometry` objects.                                                                      | Yes          | Not validation  |
| Color             | String       | Hex color value for the geometry.                                                                                   | No           | #ff0000        |
| PointStyle        | String       | Style for point geometries (Flag, Circle).                                                                          | No           | Circle         |
| PointSize         | Int          | Pixel size for points.                                                                                              | No           | 10 px          |
| PolygonFillStyle  | String       | Fill style for polygons.                                                                                            | No           | Solid          |
| PolygonFillColor  | String       | Fill color in hex for polygons.                                                                                     | No           | #ff0000        |
| Transparency      | Percentage   | Transparency setting for the geometry.                                                                               | No           | 50%            |
| BorderWidth       | Int          | Border width in pixels for polygons and lines.                                                                     | No           | 2 px           |
| BorderStyle       | String       | Style of polygon border.                                                                                            | No           | Solid          |
| ExcludeFromPadding | Boolean     | When true, the polygon does not consider image border padding.                                                      | No           | False          |

# Geometry Settings
| **Name**          | **Type**       | **Description**                                                                                                      | **Required** | **Default**   |
|-------------------|----------------|----------------------------------------------------------------------------------------------------------------------|--------------|----------------|
| Geometry          | Geometry       | Geometry of polygon, line, point, multipolygon, multiline, multipoint in WKT format.                                | Yes          | Not validation  |
| Label             | String         | Label to display on the surface of the geometry.                                                                   | No           | Empty          |
| Offset            | Array<Double>  | Offset of the label.                                                                                                 | No           | Null           |
