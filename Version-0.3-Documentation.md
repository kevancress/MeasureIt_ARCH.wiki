# MeasureIt - ARCH v0.3, Dimension, Annotation and Linework tools for Blender 2.8
MeasureIt - ARCH is based off of Antonio Vazquez's [MeasureIt Addon](https://www.youtube.com/watch?v=R0jCdCoaRvs). 
 
### Click the image below to check out the v0.3 Release Video
[![Release Thumb](https://user-images.githubusercontent.com/16860574/60282758-b6922d80-98d5-11e9-94df-d3872c63d4f9.png)](https://youtu.be/MWo87QvcEPk)


## INSTALLATION

### Add-on Installation
1. Download "MeasureIt-ARCH_v03.zip" below
2. Open Blender 2.8 (you can get the latest build [here](https://builder.blender.org/download/))
3. Open the Add-on Preferences (Edit -> Preferences -> Add-ons) and click install.

![doc__Install](https://user-images.githubusercontent.com/16860574/59817579-7daef300-92ee-11e9-94c0-d88279543089.png)

4. Navigate to and double click on "MeasureIt-ARCH_v03.zip"
5. Click the Checkbox to enable the Add-on

### Application Template Installation 
![doc__App Temp](https://user-images.githubusercontent.com/16860574/59817583-83a4d400-92ee-11e9-8c9a-253888e6b7b4.png)

MeasureIt-ARCH v0.2 comes with a Blender application template which includes a set of default Styles.
To install the Application Template;
1. Download "MeasureIt-ARCH_v02_AppTemplate.zip"
2. Open Blender 2.8
3. Select the Blender Icon -> Install Application Template
4. Navigate to and double click on "MeasureIt-ARCH_v02_AppTemplate.zip"

Now when creating a new blender file, either from the splash screen or from File -> New, you should see the MeasureIt-ARCH option . 

## FEATURES & USER INTERFACE

## Main Tool Panel
<img align="right" src="https://user-images.githubusercontent.com/16860574/59817587-8acbe200-92ee-11e9-84bc-0a80ff1cef77.png">

The main tool panel is where you can add MeasurIt-ARCH Items to your 3D scene. This toolbar is located in the **3D Viewport Editor** and can be accessed by **pressing the "n" key**


#### Show / Hide MeasureIt Toggle
 - Shows and hides all items created by MeasureIt-ARCH


#### Selected Object Only Toggle (Ghost Icon)
- When disabled, MeasureIt-ARCH will only show items belonging to currently selected objects

### Add Dimensions

#### Aligned
- Adds an Aligned Dimension between 2 Objects or Vertices
    - Object Mode: Select two objects and then press the Aligned Button
    - Edit Mode: Select two or more Vertices and press the Aligned Button

#### Axis
- Adds a Dimension that measures along a single Axis between 2 Objects or Vertices
    - Object Mode: Select two objects and then press the Aligned Button
    - Edit Mode: Select two or more Vertices and press the Aligned Button
- **Axis Selection** Lets you pick the axis to be measured on creation

#### Angle (Edit Mode Only)
- Adds an angle dimension for 3 selected vertices.
    - The 2nd vertex selected defines the corner of the angle.
    
#### Dimension Style (Color Swatch Icon)
- Lets you select a style to be assigned to new dimension on creation.
    - **Note** This option will not be visible if you have not created any styles.

#### View Plane (Axis Icon)
- Lets you select the preferred view plain for new dimensions (used to automatically place dimensions on creation)
    - **XY Plane (Plan View):** Dimensions placed to be viewed from the top or bottom
    - **YZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the left or right
    - **XZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the front or back
    - **None:** Dimensions placement will be based on the angles of the adjacent surfaces.

### Add Lines

#### Line (Edit Mode Only)
- Creates a Line Group from selected edges. Select the desired edges in edit mode and press the Line button.

#### Line By Crease (Object Mode Only)
- Creates a Line Group from any edges sharper than the specified crease angle.
    - **Note:** This currently uses the objects Auto-Smooth Angle (Properties -> Object Data -> Normals -> Auto Smooth) if Auto smooth is not enabled, the tool will prompt you to enter your desired minimum crease angle.

#### Line Style (Color Swatch Icon)
- Lets you select a style to be assigned to new Line Group on creation.
    - **Note** This option will not be visible if you have not created any styles in your scene.

### Add Annotations

#### Annotation
- Adds an Annotation to the selected Object or Vertex.

#### Annotation Style (Color Swatch Icon)
- Lets you select a style to be assigned to new Annotation on creation.
    - **Note** This option will not be visible if you have not created any styles in your scene.

## Scene Settings
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/60283162-89924a80-98d6-11e9-8462-664b822854c6.png">

MeasureIt-ARCH Styles & Settings can be found in the Scene Tab of the Properties Editor.

### Measureit-ARCH Styles
Styles have a nearly identical user interface to their corresponding items. Style-able properties can be found in the items settings. Some settings, like an Annotations Offset, or a Dimensions Distance are still set per item, even when using a style. 

#### Use Styles
- Initializes Styles for your Scene. After selecting Use Styles, the style selectors in the main toolbar should become visible.

### Measureit-ARCH Settings
#### Precision
- Defines the number of decimal places included in your dimensions

#### Units
- Defines the units used for Dimensions. **Automatic** Will use blenders main unit setup.
    - **Note:** Split units are only available for the "Feet' Unit Setting.

#### Show Gizmos
- Displays Dimension placement Gizmos in the 3D View
  - **Note:** This feature is still in development and may not work completely

#### Show Dimension Text
- Show or hide the text on dimension and annotation elements

#### Debug Text
- Writes Dimension Text to an image for Debug purposes

#### Evaluate Modifiers
- By Default MeasureIt-ARCH does not evaluate generative modifiers as they often give unpredictable results. Enabling this setting will make MeasureIt-ARCH attempt to evaluate these modifiers in its calculations.

#Instance Dimensions
- Will Enable Dimension Instancing.
- **Note:** Text on instanced Dimensions will not adjust to the changes in the instances scale or rotation.

## Object Settings
Dimension, Annotation, and Line Group settings can be found in Object Tab of the Properties Editor.
(**Note:** These panels will only appear if the active object has a dimension, annotation or line group associated with it. Too add dimensions, annotations or line groups use the main tool panel)

## Dimensions

<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/59817931-d16e0c00-92ef-11e9-80b5-615a78720660.png">

#### Color
- Sets Dimension Color

#### Flip Dimension (Arrows Icon) [Aligned and Axis only]
- Flips the Dimension across the axis it's measuring

#### Link Style (Link or Broken Link Icon)
- Toggles if this Dimension uses a Style

#### Visibility (Eye Icon) 
- Toggles the Dimensions visibility

#### Delete (x Icon)
- Deletes the Dimension

## Dimension Settings

#### Font
- Lets you select a custom font for the Dimension.

#### View Plane
- Set the preferred view plain for this Dimension
    - **XY Plane (Plan View):** Dimensions placed to be viewed from the top or bottom
    - **YZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the left or right
    - **XZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the front or back
    - **None:** Dimensions placement will be based on the angles of the adjacent surfaces.

#### Measurement Axis (Axis Dimensions Only)
- Select the Axis to Measure

#### Visible In View
- Limit the Dimensions visibility to a specific Camera in your scene. 
    - If no Camera is selected the Dimension will be visible in all Cameras
    - If a Camera is selected the Dimension will only be visible when that Camera is the [Active Camera](https://docs.blender.org/manual/en/dev/data_system/scenes/properties.html#scene)

#### Line Weight
- The Dimensions Line Weight

#### Distance (Radius)
- The Distance of the Dimension Text from the Objects or Vertices it's attached to.

#### Offset
- The offset distance from the ends of the Dimension line to the Vertex or Object it's attached to

#### Rotation
- Rotates the Dimension around the axis of its measurement

#### Font Size
- The Dimension font size.

#### Resolution
- The Dimension font resolution

#### Arrow Start & End
- Set the style of the dimension ends

#### Arrow Size
- Set the size of the dimension ends

#### Flip Text X
- Flips text in the horizontal direction

#### Flip Text Y
- Flips text in the vertical direction

## Line Groups

<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/59818283-3d9d3f80-92f1-11e9-9bb3-711eda47509d.png">

#### Color
- Sets Line Group Color

#### Silhouette (Cube Outline Icon)
- Draw this Line Group behind objects (inverts the Z Offset) 

#### Draw Hidden Lines(Cube with Dashed Lines Icon)
- This Line Group will still draw as dashed lines if it is behind another object.

#### Link Style (Link or Broken Link Icon)
- Toggles if this Line Group uses a Style

#### Visibility (Eye Icon)
- Toggles the Line Groups visibility

#### Delete (x Icon)
- Deletes the Line Group

### Additional Line Group Options (Chevron Icon)

#### Add to Line Group (Edit Mode Only)
- Adds selected Edges to this Line Group

#### Remove from Line Group (Edit Mode Only)
- Removes selected Edges from this Line Group

## Line Group Settings

#### Line Wight
- Set The Line Groups line weight

#### Z Offset
- Tweaks the Line Groups Distance from the screen. Higher values move the Lines closer to the screen.
    - This is useful for adjusting Line Groups that don't appear to be drawing correctly (Jagged Edges Etc)
    - This Value in inverted when the Silhouette toggle is enabled, Higher values will move lines further backwards
    - *Note:* In most cases this value won't need to be adjusted.

#### Hidden Line Color (Only Available if Draw Hidden Lines is Enabled)
- Sets the color of hidden lines

#### Hidden Line Weight (Only Available if Draw Hidden Lines is Enabled)
- Sets the line weight of hidden lines

#### Dash Scale (Only Available if Draw Hidden Lines is Enabled)
- Changes the dash size of hidden lines. Larger values make smaller dashes






## Annotations
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/59818558-62de7d80-92f2-11e9-864d-7612d4079305.png">

#### Annotation Text
- Sets the text for the annotation

#### Color
- Sets Annotation Color

#### Link Style (Link or Broken Link Icon)
- Toggles if this Annotation uses a Style

#### Visibility (Eye Icon)
- Toggles the Annotations visibility

#### Delete (x Icon)
- Deletes the Annotation

## Annotation Settings

#### Font
- Lets you select a custom font for the Annotation from your system.

#### Text Source
- MeasureIt-ARCH can pull annotation text from an objects [Custom Properties](https://docs.blender.org/manual/en/dev/data_system/custom_properties.html?)metadata. This field defines the source custom property.

#### Size
- The Annotation font size

#### Resolution
- The Annotation font resolution

#### Endcap
- **Dot** Adds a Circle to the end of the Dimension Leader
- **Triangle** Adds an Arrow to the end of the Dimension Leader

#### Endcap Size
- Sets the size of the Dimension Leader Endcap

#### Line Weight
- Line Wright of the Annotation leader

#### Offset
- The XYZ offset from the object or vertex that the annotation is attached to.

#### Rotation
- The XYZ rotation of the annotation text

#### Flip Text X
- Flips text in the horizontal direction

#### Flip Text Y
- Flips text in the vertical direction




## Rendering
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/59818766-41ca5c80-92f3-11e9-978f-70d0a79a9b92.png">

MeasureIt-ARCH Render Settings can be found in the Render Panel of the Properties Editor. Currently this renders all MeasureIt-ARCH items to an image file which can be layered over blenders render in the compositor.

#### Measureit-ARCH Image
-Renders a Still Image
 - *Note:* If 'Save Render to Output' is not enabled the rendered image will only be stored in an image data-block

#### MeasureIt-ARCH Animation
- Renders the full frame range of the current scene
- Animation Renders can be Cancled with the Esc key, or by Right Clicking in the 3D View
 - *Note:* A 3D Viewport window must be open for MeasureIt-ARCH to render animations
 - *Note:* Animation frames will be saved to the Output path defined in the Render Panel

#### Save Render to Output
- Saves Still Image renders to the Output path defined in the Render Panel after rendering




