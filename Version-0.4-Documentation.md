
# MeasureIt - ARCH v0.4 Documentation

## INSTALLATION

### Add-on Installation
1. Download "MeasureIt-ARCH_v04.zip"
2. You must be using Blender 2.8 or higher (you can get the latest stable build [here](https://www.blender.org/download/))
3. Open the Add-on Preferences (Edit -> Preferences -> Add-ons) and click install.

![90_Ap_Documentation-doc__Install](https://user-images.githubusercontent.com/16860574/82156285-49b6b780-9848-11ea-9d0c-00d931a3e507.png)


4. Navigate to and double click on "MeasureIt-ARCH_v04.zip"
5. Click the Checkbox to enable the Add-on

 

## FEATURES & USER INTERFACE

### Main Tool Panel

The main tool panel is where you can add MeasureIt-ARCH Items to your 3D scene. This toolbar is located in the **3D Viewport ** and can be accessed by **pressing the "n" key**

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82161852-30286680-986e-11ea-87dc-409d36c4a1ef.png">


### Show / Hide MeasureIt Toggle
 - Shows and hides all items created by MeasureIt-ARCH

### Selected Object Only Toggle (Ghost Icon)
- When disabled, MeasureIt-ARCH will only show items belonging to currently selected objects

### Show Gizmo's (Arrow Icon)
- When enabled MeasureIt-ARCH will show gizmo's for the selected object.


### Add Dimensions

### Aligned
- Adds an Aligned Dimension between 2 Objects or Vertices
    - Object Mode: Select two objects and then press the Aligned Button
    - Edit Mode: Select two or more Vertices and press the Aligned Button

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157156-d0ba5e80-984d-11ea-891f-1db505ebf298.png">


### Axis
- Adds a Dimension that measures along a single Axis between 2 Objects or Vertices
    - Object Mode: Select two objects and then press the Aligned Button
    - Edit Mode: Select two or more Vertices and press the Aligned Button
- **Axis Selection** Lets you pick the axis to be measured on creation

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157159-d6b03f80-984d-11ea-9cd0-1f7caf70c154.png">


### Bounds (Object Mode Only)
- Adds a set of dimensions that measure the Bounding Box of the selected object
- **Axis Selection** Lets you pick the axes to be displayed on creation


### Angle (Edit Mode Only)
- Adds an angle dimension for 3 selected vertices.
    - The 2nd vertex selected defines the corner of the angle.

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157168-e4fe5b80-984d-11ea-995c-42419fba8cd2.png">


### Arc (Edit Mode Only)
- Adds an arc dimension circumscribing the 3 selected vertices.

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157179-f21b4a80-984d-11ea-96eb-fd53bfd061c6.png">

### Area (Edit Mode Only)
- Adds an Area dimension to the selected faces
- *Note:* the area dimension text will be placed at the center of the active face.

### Dimension Style (Color Swatch Icon)
- Lets you select a style to be assigned to new dimension on creation.

### View Plane (Axis Icon)
- Lets you select the preferred view plain for new dimensions (used to automatically place dimensions on creation)
    - **XY Plane (Plan View):** Dimensions placed to be viewed from the top or bottom
    - **YZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the left or right
    - **XZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the front or back
    - **None:** Dimensions placement will be based on the angles of the adjacent surfaces.

### Add Lines

### Line Group (Edit Mode Only)
- Creates a Line Group from selected edges. Select the desired edges in edit mode and press the Line button.

### Line Group by Crease (Object Mode Only)
- Creates a Line Group from any edges sharper than the specified crease angle.

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157193-02332a00-984e-11ea-9b29-4071ed993788.png">

### Line Style (Color Swatch Icon)
- Lets you select a style to be assigned to new Line Group on creation.
    - **Note** This option will not be visible if you have not created any styles in your scene.

### Add Annotations

### Annotation
- Adds an Annotation to the selected Object or Vertex.

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157212-12e3a000-984e-11ea-90b9-6a6f74fb11d5.png">

### Annotation Style (Color Swatch Icon)
- Lets you select a style to be assigned to new Annotation on creation.
    - **Note** This option will not be visible if you have not created any styles in your scene.


 


## Scene Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156363-c0ec4b80-9848-11ea-8f0f-dc44527eddbb.png">

MeasureIt-ARCH Styles & Settings can be found in the Scene Tab of the Properties Editor.

### MeasureIt-ARCH Styles

Styles have a nearly identical user interface to their corresponding items. Style-able properties can be found in the item’s settings. Some settings, like an Annotations Offset, or a Dimensions Distance are still set per item, even when using a style.

<br/><br/>
<br/><br/>
<br/><br/>
<br/><br/>

## MeasureIt-ARCH Unit Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156377-ccd80d80-9848-11ea-8fbb-b539bae3aae0.png">

MeasureIt-ARCH unit setting can be found in Blender's Scene Settings under the Units panel. MeasureIt-ARCH makes use of Blender's Scene Unit System.

### Metric Precision
- Defines the number of decimal places included in your dimensions when using the Metric Unit System

### Imperial Precision
- Fractional Precision to be used when using the Imperial Unit System


## MeasureIt-ARCH  Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156387-da8d9300-9848-11ea-997e-1fab3a855528.png">

### Show Dimension Text
- Show or hide the text on dimension and annotation elements

### Debug Text
- Writes Dimension Text to an image for Debug purposes

### Evaluate Depsgraph
- Evaluate Blender's Dependency Graph before drawing MeasureIt-ARCH elements. By default, MeasureIt-ARCH does not evaluate the Dependency Graph as some generative modifiers can give unpredictable results. Enabling this setting will make MeasureIt-ARCH attempt to evaluate these modifiers, in its calculations.

### Instance Dimensions
- Will Enable Dimension Instancing.
- **Note:** Text on instanced Dimensions will not account for changes in the instances local scale or rotation.

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157227-20008f00-984e-11ea-91f5-db8a63f5b1b2.png">



 


## Object Settings
Dimension, Annotation, and Line Group settings can be found in Object Tab of the Properties Editor.
(**Note:** These panels will only appear if the active object has a dimension, annotation or line group associated with it. Too add dimensions, annotations or line groups use the main tool panel)


 


## Dimensions

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156439-0577e700-9849-11ea-92ff-1d0803e4ab71.png">

### Color
- Sets Dimension Color

### Link Style (Link or Broken Link Icon)
- Toggles if this Dimension uses a Style

### Visibility (Eye Icon)
- Toggles the Dimensions visibility

### Delete (x Icon)
- Deletes the Dimension


## Dimension Menu (Chevron Icon)

### Add to Area (Edit Mode Only)
- Adds selected Faces to the active Area Dimension

### Remove from Area (Edit Mode Only)
- Removes selected Faces from the active Area Dimension

### Cursor to Arc Origin
- Snaps the 3D cursor to the center of the active Arc Dimension


## Dimension Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156466-1f192e80-9849-11ea-83ff-7c7480ed05a0.png">

### Font
- Lets you select a custom font for the Dimension.

### View Plane
- Set the preferred view plain for this Dimension
    - **XY Plane (Plan View):** Dimensions placed to be viewed from the top or bottom
    - **YZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the left or right
    - **XZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the front or back
    - **None:** Dimensions placement will be based on the angles of the adjacent surfaces.

### Measurement Axis (Axis & Bounds Dimensions Only)
- Select the Axis to Measure

### Visible In View
- Limit the Dimensions visibility to a specific Camera in your scene.
    - If no Camera is selected the Dimension will be visible in all Cameras
    - If a Camera is selected the Dimension will only be visible when that Camera is the [Active Camera](https://docs.blender.org/manual/en/dev/data_system/scenes/properties.html#scene)

### Line Weight
- The Dimensions Line Weight

### Distance
- The Distance of the Dimension Text from the Objects or Vertices it's attached to.

### Radius (Arc and Angle Dimensions Only)
- The Distance of the Dimension Text from the center of the Arc or Angle.

### Offset
- The offset distance from the ends of the Dimension line to the Vertex or Object it's attached to

### Rotation
- Rotates the Dimension around the axis of its measurement

### Font Size
- The Dimension font size.

### Resolution
- The Dimension font resolution

### Alignment
- The Dimension text alignment relative to the dimension line (Left, Center, Right)

### Arrow Start & End
- Set the style of the dimension terminations

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157257-50e0c400-984e-11ea-9e42-6d1d0b8bafe6.png">


### Arrow Size
- Set the size of the dimension terminations

### Arrow Angle
- Set the angle of triangle and arrow terminations

### Draw In Front
- Makes this element Ignore Visibility tests.

### Evaluate Depsgraph
- Evaluate Blender's Dependency Graph before drawing this MeasureIt-ARCH element.


 

## Line Groups

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156488-37894900-9849-11ea-8944-34350be6df58.png">

### Color
- Sets Line Group Color

### Draw Hidden Lines (Cube with Dashed Lines Icon)
- This Line Group will draw hidden lines as dashed lines.

### Link Style (Link or Broken Link Icon)
- Toggles if this Line Group uses a Style

### Visibility (Eye Icon)
- Toggles the Line Groups visibility

### Delete (x Icon)
- Deletes the Line Group

 

## Line Group Menu (Chevron Icon)

### Add to Line Group (Edit Mode Only)
- Adds selected Edges to this Line Group

### Remove from Line Group (Edit Mode Only)
- Removes selected Edges from this Line Group


 


## Line Group Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156603-1412ce00-984a-11ea-90be-8c9066f98e13.png">

### Line Weight
- Set the Line Groups line weight

### Line Weight Group
- Use a vertex groups values to modify the line weight

### Influence
- Adjust the influence of the Line Weight Group

### Z Offset
- Tweaks the Line Groups Distance from the screen in Clip Space. Higher values move the Lines closer to the screen.
    - This is useful for adjusting Line Groups that don't appear to be drawing correctly (Jagged Edges etc.)
    - Making this value negative allows for the drawing of silhouettes. Higher values will move lines further backwards

<img width="600" src="https://user-images.githubusercontent.com/16860574/82156709-e712eb00-984a-11ea-9291-bcf1035b9d27.png">

### Extension
- Adds a slight over-extension to each line segment in this Line Group

<img width="600" src="https://user-images.githubusercontent.com/16860574/82156715-ef6b2600-984a-11ea-938b-b20ed26af4c4.png">


### Hidden Line Color (Only Available if Draw Hidden Lines is Enabled)
- Sets the color of hidden lines

### Hidden Line Weight (Only Available if Draw Hidden Lines is Enabled)
- Sets the line weight of hidden lines

### Dash Scale (Only Available if Draw Hidden Lines or Draw Dashed is Enabled)
- Changes the dash size of dashed lines. Larger values make smaller dashes

### Dash Spacing (Only Available if Draw Hidden Lines or Draw Dashed is Enabled)
- Changes the dash spacing for dashed lines. 0.5 gives even spacing.

### Draw Dashed
- Draws all lines in this Line Group as dashed lines, regardless of visibility

### Screen Space Dashes
- Calculates Dash Spacing in Screen Space. Useful to achieve more even dashes in still renders when some lines are nearly parallel to the view. Can cause dashes to appear to 'slide' along edges when used in animations.

### Draw In Front
- Makes this element Ignore Visibility tests.

### Evaluate Depsgraph
- Evaluate Blender's Dependency Graph before drawing this MeasureIt-ARCH element.


 


## Annotations

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156731-027df600-984b-11ea-8330-94ec23b80ef7.png">

### Color
- Sets Annotation Color

### Link Style (Link or Broken Link Icon)
- Toggles if this Annotation uses a Style

### Visibility (Eye Icon)
- Toggles the Annotations visibility

### Delete (x Icon)
- Deletes the Annotation

 

## Annotation Menu (Chevron Icon)

### Add Text Field
- Adds a text field to the selected Annotation

### Remove Text Field
- Removes the last text field from the selected Annotation

 

## Annotation Settings

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82156744-0e69b800-984b-11ea-8a29-63fb31c53f54.png">


### Text Field
- Sets the text for the annotation
- Annotations can have multiple text fields, each new text field will display as a new line in the Annotation Text

### Font
- Lets you select a custom font for the Annotation from your system.

### Text Source
- MeasureIt-ARCH can pull annotation text from an objects [Custom Properties](https://docs.blender.org/manual/en/dev/data_system/custom_properties.html?) metadata. This field defines the source custom property.
- If two text fields are available, MeasureIt-ARCH will use the first to display the custom properties name, and the second to display the value. If only one text field is available, only the value will be displayed.

### Size
- The Annotation font size

### Resolution
- The Annotation font resolution

### Justification
- Text Justification relative to the end of the Annotation leader line (Left, Center, Right)

### Position
- Text Position relative to the end of the Annotation leader line (Top, Middle, Bottom)

### Endcap
- **Dot** Adds a Circle to the end of the Annotation Leader
- **Triangle** Adds an Arrow to the end of the Annotation Leader

### Endcap Size
- Sets the size of the Dimension Leader Endcap

### Line Weight
- Line Wright of the Annotation leader

### Offset
- The XYZ offset from the object or vertex that the annotation is attached to.

### Rotation
- The XYZ rotation of the annotation text

### Draw In Front
- Makes this element Ignore Visibility tests.

 

## Rendering

<img align="right" width="300" src="https://user-images.githubusercontent.com/16860574/82157117-905ae080-984d-11ea-9840-41a272f6c10e.png">

MeasureIt-ARCH Render Settings can be found in the Render Panel of the Properties Editor. Currently this renders all MeasureIt-ARCH items to an image file which can be layered over Blender's render in the compositor.

### MeasureIt-ARCH Image
-Renders a Still Image
 - *Note:* If 'Save Render to Output' is not enabled the rendered image will only be stored in an image data-block within Blender.

### MeasureIt-ARCH Animation
- Renders the full frame range of the current scene
- Animation Renders can be Cancelled with the Esc key, or by Right Clicking in the 3D View
 - *Note:* A 3D Viewport window must be open for MeasureIt-ARCH to render animations
 - *Note:* Animation frames will be saved to the Output path defined in the Render Panel

### Save Render to Output
- Saves Still Image renders to the Output path defined in the Render Panel after rendering

<img width="600" src="https://user-images.githubusercontent.com/16860574/82157128-9bae0c00-984d-11ea-81bd-fadbb9388184.png">
