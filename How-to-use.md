# Guide to Using the MapImage Service
The MapImage Service generates static map images based on a structured input payload, which includes various customizable settings. This guide covers how to construct an example payload and explains each setting to help you create map images tailored to your needs.

## 1. Basic Setup and Payload Structure
To use the MapImage Service, create a JSON payload with specific settings. Here's a breakdown of each part of the example payload:

```json
{
  "height": 500,
  "width": 806,
  "mapType": "Classic",
  "minZoomLevel": 100,
  "padding": 20,
  "outputFormat": "Jpeg",
  "additionalLayers": [
    {
      "endpoint": "https://vanda-geo.miljoeportal.dk/geoserver/wms?SERVICE=WMS",
      "name": "vanda:dvfi",
      "style": "vanda:DVFI",
      "cqlFilter": "",
      "order": 1,
      "includedLegend": true,
      "transparency": 0
    }
  ],
  "geometryLayers": [ 
    {
      "geometries": [
        {
          "geometry": "POLYGON((508659.05920029513 6260778.005535635,508387.8988516881 6257252.076915994,508218.00586986274 6255042.939296976,514392.85344655265 6258572.206944872,508659.05920029513 6260778.005535635))",
          "label": "16,86 km2",
          "offset": null
        }
      ],
      "color": "rgba(0, 167, 209, 1)",
      "pointStyle": "Circle",
      "pointSize": 5,
      "polygonFillStyle": "Hollow",
      "transparency": 0,
      "borderStyle": "Solid",
      "borderWidth": 3,
      "order": 1
    }
  ],
  "northIndicator": "None",
  "legendBox": "TopRight",
  "scaleBarValue": "None",
  "scaleBar": "BottomLeft",
  "byPassGisValidation": true,
  "offset": [
    14,
    0
  ]
}
```

## 2. Configuring General Settings
- `height (Int)`: Defines the image height in pixels. Default is 500.
- `width (Int)`: Defines the image width in pixels. Default is 800.
- `mapType (Enum)`: Background type for the map, options include:
  - `"Classic"` - Standard map view.
  - `"Dimmed"` - Muted color palette.
  - `"Orto"` - Aerial or satellite view.
- `minZoomLevel (Int)`: Minimum zoom level in meters, based on the image’s width or height. Example: 1000.
- `padding (Percentage)`: Adds padding (e.g., 20%) between shapes and the image borders.
- `outputFormat (String)`: Defines the format of the output image, options are "Png", "Jpg", etc.

## 3. Adding Geometries with Geometry Layers
Use `geometryLayers` to specify shapes and style each layer independently.

**Geometry Layer Structure**
- `geometries` *(Array of Geometry Objects)*: Define the individual shapes in Well-Known Text (WKT) format.
  - **Example Geometry:**
  ```json
  {
      "geometries": [
        {
          "geometry": "POLYGON((508659.05920029513 6260778.005535635,508387.8988516881 6257252.076915994,508218.00586986274 6255042.939296976,514392.85344655265 6258572.206944872,508659.05920029513 6260778.005535635))",
          "label": "16,86 km2",
          "offset": null
        }
      ],
      "color": "rgba(0, 167, 209, 1)",
      "pointStyle": "Circle",
      "pointSize": 5,
      "polygonFillStyle": "Hollow",
      "transparency": 0,
      "borderStyle": "Solid",
      "borderWidth": 3,
      "order": 1
    }
  ```
- `color (Hex String)`: Sets color for the geometry (e.g., #fb9a99).
- `pointStyle (String)`: Style for point geometries, options are "Circle" and "Flag".
- `pointSize (Int)`: Size of points in pixels.
- `polygonFillStyle (String)`: Pattern to fill polygons. Options include "Solid", "BackwardDiagonal". *(Follow http://mapsui.com/api/Mapsui.Styles.FillStyle.html)*
- `polygonFillColor (Hex String)`: Fill color for polygons (e.g., #0062FF).
- `borderStyle (String)`: Style of polygon borders, options are "Solid", "Dashed". *(Follow http://mapsui.com/api/Mapsui.Styles.PenStyle.html)*
- `borderWidth (Int)`: Width of polygon borders in pixels.
- `transparency (Percentage)`: Level of transparency (0–100).
- `excludeFromPadding (Boolean)`: When true, this layer ignores padding settings.
- `order (Int)`: Display order of the layer.

## 4. Map Indicators and Legend
- `northIndicator (String)`: Position of the north indicator:
  - Options include `"None"`, `"TopLeft"`, `"BottomLeft"`, `"TopRight"`, `"BottomRight"`.
- `legendBox (String)`: Position of the legend box:
  - Options include `"None"`, `"TopLeft"`, `"BottomLeft"`, `"TopRight"`, `"BottomRight"`.
- `scaleBar (String)`: Position of the scale bar on the image:
  - Options include `"None"`, `"TopLeft"`, `"BottomLeft"`, `"TopRight"`, `"BottomRight"`.

## 5. Advanced Options
- `byPassGisValidation (Boolean)`: Enables bypassing GIS validation for certain geometries, set to true to skip.
- `offset (Array of Int)`: Adjusts the X and Y coordinates for the viewport, useful for fine-tuning positioning.

## 6. Configuring Additional Layers
The `additionalLayers` section allows you to enhance your map by adding extra layers beyond the main geometry layers. These layers can include additional data points, shapes, or other visual elements that improve the informational content of the map image.

**Additional Layers Structure**
```
"additionalLayers": [
    "additionalLayers": [
      {
          "endpoint": "https://vanda-geo.miljoeportal.dk/geoserver/wms?SERVICE=WMS",
          "name": "vanda:dvfi",
          "style": "vanda:DVFI",
          "cqlFilter": "",
          "order": 1,
          "includedLegend": true,
          "transparency": 0
      }
  ]
]
```
**Properties for Each Layer**

Each layer in the `additionalLayers` array can have the following properties:

- `endpoint (String, Required)`: The URL of the WMS or WFS service that provides the additional layers displayed on the background map. This property is mandatory.

- `name (String)`: The name of the layer retrieved from the specified endpoint. This is particularly relevant for WMS layers.

- `style (String)`: The style of the layer fetched from the endpoint. This applies to WMS layers and can control the visual representation of the layer.

- `cqlFilter (String)`: A Common Query Language (CQL) filter that can be implemented when calling the geo server. This allows for more granular control over which features are retrieved based on specified conditions.

- `order (Int)`: Determines the display order of the layer in the image. This property is optional and should be within the range of 1 to 100.

- `includedLegend (Boolean)`: Indicates whether to include a legend for the layer. The default value is false, meaning legends will not be included unless explicitly set to true.

- `transparency (Int)`: Defines the transparency level of the layer, where a value of 0 means fully opaque and 100 means fully transparent. The default value is 50, which allows for a balanced view of underlying layers.

## 7. Send Request
After preparing the JSON payload, send a `POST` request to the following URL to generate the image: `https://mapimageservice.{env}.miljoeportal.dk/api/MapImageFunc`

**Example Request**
![alt text](image.png)

**Example Result**
The result will be returned as base64:
![alt text](image-1.png)
