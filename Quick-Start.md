**Step 1: Create Your JSON Payload**
To generate a static map image, you need to construct a JSON payload that defines the desired map settings and geometry layers. Below is an example payload that includes the basic configuration:

```
{
  "height": 500,
  "width": 800,
  "mapType": "Classic",
  "geometryLayers": [
    {
      "geometries": [
        {
          "geometry": "POLYGON((695169.9 6191751.7, 694259.8 6191431.6, 694183.0 6192519.0, 695169.9 6191751.7))",
          "label": "Example Polygon"
        }
      ],
      "color": "#fb9a99",
      "pointStyle": "Circle",
      "pointSize": 10,
      "polygonFillStyle": "Solid",
      "polygonFillColor": "#0062FF",
      "borderStyle": "Solid",
      "borderWidth": 2,
      "transparency": 50,
      "excludeFromPadding": false,
      "order": 1
    }
  ],
  "byPassGisValidation": true
}
```

**Step 2: Configure General Settings**
- **height**: Set the height of the map image (e.g., 500 pixels).
- **width**: Set the width of the map image (e.g., 800 pixels).
- **mapType**: Choose the background type for the map (e.g., "Classic").

**Step 3: Define Geometry Layers**
Within the geometryLayers array, specify the shapes you want to include on the map:

- **geometryLayers (Array)**: This array contains the geometry layers to be displayed on the map. Each layer can define multiple geometries and their styles.
    - **geometries**: An array of geometry objects defined in Well-Known Text (WKT) format.
        - **geometry**: Define the shape (e.g., a polygon).
        - **label**: Provide a label for the geometry.
- Layer Styling Options:
    - **color**: Set the border color (e.g., `"#fb9a99"`).
    - **pointStyle**: Specify the style for point geometries (e.g., `"Circle"`).
    - **pointSize**: Define the size of point geometries (e.g., `10` pixels).
    - **polygonFillStyle**: Choose the fill style for polygons (e.g., `"Solid"`).
    - **polygonFillColor**: Set the fill color for polygons (e.g., `"#0062FF"`).
    - **borderStyle**: Define the style for polygon borders (e.g., `"Solid"`).
    - **borderWidth**: Specify the width of the polygon borders (e.g., `2` pixels).
    - **transparency**: Set the transparency level (0–100; e.g., `50`).
    - **order**: Specify the display order of the layer (e.g., `1`).

**Step 4: Send Your Request**
After preparing your JSON payload, you can send a `POST` request to the following URL to generate the map image:
`https://mapimageservice.{env}.miljoeportal.dk/api/MapImageFunc`

Replace `{env}` with the appropriate environment for your use case (e.g., udv, test, demo).

![alt text](image-2.png)

**Step 5: Process the Response**
The service will respond with the generated map image, typically in base64 format. You can then decode this base64 string to display or save the image as needed.