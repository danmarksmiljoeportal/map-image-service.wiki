
# How it Works
The MapImage Service processes the input JSON payload to generate a static map image based on the configurations provided. Here's a step-by-step breakdown of how each component of the payload is used to create a customized map image.

**Step 1: Receive and Parse the Payload**

The service receives the JSON payload via a POST request. This payload specifies the map's dimensions, layers, appearance settings, and any additional data layers.

**Key Components of the Payload:**

**1. General Map Settings** (e.g., `height`, `width`, `mapType`, `outputFormat`): These settings define the map's size, type, and file format, which dictate the base characteristics of the generated image.

**2. Map Layers**:
    - **Geometry Layers:** The `geometryLayers` section provides additional shapes, points, or polygons overlaid on the map with specified colors and styles.
    - **Additional Layers:** The `additionalLayers` section incorporates external WMS/WFS layers onto the map, pulling from endpoints and applying optional styles and filters.

**Step 2: Layer Rendering and Styling**
Each layer is processed and rendered in the following order:

- **Background and Map Type:** The service first sets the base layer, using the specified `mapType` (e.g., "Classic," "Dimmed") as the initial visual style.
- **Geometry Layers**: These are rendered next, based on the order defined in the payload. Each geometry is styled according to its attributes (`color`, `pointStyle`, `polygonFillColor`, etc.), including optional labeling and transparency.
- **Additional Layers**: WMS or WFS layers are added on top of the map, integrating external data from the specified `endpoint`. These layers are displayed according to their order and transparency, allowing for multiple overlays while maintaining visibility of lower layers.

**Step 3: Apply Indicators, Legend, and Scale Bar**
The service places map indicators (e.g., `northIndicator`, `legendBox`, `scaleBar`) at the defined positions on the map. For `additionalLayers`, legends can be toggled with `includedLegend` to add relevant map symbols and layer explanations.

**Step 4: Output and Delivery**
Once all components are rendered, the service compiles the map into the specified `outputFormat` (e.g., PNG, JPG):

- **GIS Validation** (if applicable): If byPassGisValidation is set to true, certain validations are bypassed, allowing for more lenient geometry input.
- **Final Output**: The map image is encoded in the specified format, often returned as a base64 string for easy embedding or retrieval.

## Advanced Options
- **byPassGisValidation (Boolean)**: If set to true, this option allows certain validations to be bypassed, making geometry input more lenient.
- **offset (Array of Int)**: Adjusts the X and Y coordinates for the viewport, useful for fine-tuning positioning.

## Example Workflow
1. **Input**: User submits the payload with general map settings, geometry and additional layers, and any additional indicators.
2. **Processing**: The MapImage Service parses and renders each layer, applies styles, adds the legend and scale bar, and outputs the final image.
3. **Output**: The generated image is returned in the specified format, ready for display or further usage.