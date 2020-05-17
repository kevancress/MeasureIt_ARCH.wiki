# MeasureIt - ARCH v0.1, Dimension, Annotation and Linework tools for Blender 2.8
MeasureIt - ARCH is based off of Antonio Vazquez's [MeasureIt Addon](https://www.youtube.com/watch?v=R0jCdCoaRvs). 
(Edit: March 25 2019 5:39PM, New .zip with compatibility fixes for OSX)
 
### Click the image below to check out the introduction video
[![MeasureIt-ARCH Intro Video](https://user-images.githubusercontent.com/16860574/54844536-8c651a00-4cad-11e9-8139-7c4e7be64797.png)](https://www.youtube.com/watch?v=QL_ArANpsVU&t)

## INSTALLATION

### Add-on Installation
1. Download "measureit_arch_v01.zip" below
2. Open Blender 2.8 (you can get the latest build [here](https://builder.blender.org/download/))
3. Open the Add-on Preferences (Edit -> Preferences -> Add-ons) and click install.
![Install](https://user-images.githubusercontent.com/16860574/54397683-adb27e80-468d-11e9-964e-dcd0f696107d.png)
4. Navigate to and double click on "measureit_arch_v01.zip"
5. Click the Checkbox to enable the Add-on

### Application Template Installation 
MeasureIt-ARCH v0.1 comes with a Blender application template which includes a set of default Styles.
To install the Application Template;
1. Download "MeasureIt_arch_v01_app_template.zip"
2. Open Blender 2.8
3. Select File -> Install Application Template
4. Navigate to and double click on "MeasureIt_arch_v01_app_template.zip"

Now when creating a new blender file, either from the splash screen or from File -> New, you should see the MeasureIt-ARCH option . 

## FEATURES & USER INTERFACE

## Main Tool Panel
<img align="right" src="https://user-images.githubusercontent.com/16860574/54558026-08502100-4993-11e9-9aae-f6e177a27a00.png">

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
 

#### Angle (Edit Mode Only)
- Adds an angle dimension for 3 selected vertices.
    - The 2nd vertex selected defines the corner of the angle.
    - **Known Issue:** Angle Dimensions don't currently draw properly for angles > 90 degrees 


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
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/54563645-1ce6e600-49a0-11e9-84ef-eccda739dd32.png">

MeasureIt-ARCH Styles & Settings can be found in the Scene Tab of the Properties Editor.

### Styles
#### Use Styles
- Initializes Styles for your Scene. After selecting Use Styles, the style selectors in the main toolbar should become visible.

### Dimension Settings
#### Precision
- Defines the number of decimal places included in your dimensions

#### Units
- Defines the units used for Dimensions. **Automatic** Will use blenders main unit setup.
    - **Note:** Split units are only available for the "Feet' Unit Setting.

#### Distances
- *Currently Not Implemented*

#### Texts
- *Currently Not Implemented*

#### Scale Override 
- *Currently Not Implemented*

#### Style Override
- *Currently Not Implemented*

## Object Settings
Dimension, Annotation, and Line Group settings can be found in Object Tab of the Properties Editor.
(**Note:** These panels will only appear if the active object has a dimension, annotation or line group associated with it. Too add dimensions, annotations or line groups use the main tool panel)

![Documentation_Object Settings](https://user-images.githubusercontent.com/16860574/54564718-de9ef600-49a2-11e9-9eda-98692c31a0f8.png)


## Annotations
![Documentation_Annotation Bar](https://user-images.githubusercontent.com/16860574/54564681-c333eb00-49a2-11e9-8c4f-3d37343babfb.png)

#### Visibility (a Icon)
- Toggles the Annotations visibility

#### Link Style (Link or Broken Link Icon)
- Toggles if this Annotation uses a Style

#### Settings (Gear Icon)
- Toggles the visibility of the Annotation Settings

#### Color
- Sets Annotation Color

#### Annotation Text
- Sets the text for the annotation

#### Delete (x Icon)
- Deletes the Annotation

## Annotation Settings
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/54565012-959b7180-49a3-11e9-81d8-d1a22b23b9d9.png">

#### Font
- Lets you select a custom font for the Annotation from your system.

#### Line Weight
- Line Wright of the Annotation leader

#### Text Source
- MeasureIt-ARCH can pull annotation text from an objects [Custom Properties](https://docs.blender.org/manual/en/dev/data_system/custom_properties.html?)metadata. This field defines the source custom property.

#### Size
- The Annotation font size

#### Resolution
- The Annotation font resolution

#### Offset
- The XYZ offset from the object or vertex that the annotation is attached to.

#### Rotation
- The XYZ rotation of the annotation text

#### Flip Text X
- Flips text in the horizontal direction

#### Flip Text Y
- Flips text in the vertical direction

## Dimensions
![Documentation_Dimension Bar](https://user-images.githubusercontent.com/16860574/54565575-0db66700-49a5-11e9-8ac4-c8c4f2609eca.png)

#### Visibility (Dimension Icon) 
- Toggles the Dimensions visibility

#### Link Style (Link or Broken Link Icon)
- Toggles if this Dimension uses a Style

#### Settings (Gear Icon)
- Toggles the visibility of the Dimension Settings

#### Flip Dimension (Arrows Icon)
- Flips the Dimension across the axis it's measuring

#### Color
- Sets Dimension Color

#### Dimension Name
- Give the Dimension a Unique Name

#### Delete (x Icon)
- Deletes the Dimension

## Dimension Settings
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/54566569-96ce9d80-49a7-11e9-9c60-720c1bdef765.png">

#### View Plane
- Set the preferred view plain for this Dimension
    - **XY Plane (Plan View):** Dimensions placed to be viewed from the top or bottom
    - **YZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the left or right
    - **XZ Plane (Section/ Elevation View):** Dimensions placed to be viewed from the front or back
    - **None:** Dimensions placement will be based on the angles of the adjacent surfaces.

#### Visible In View
- Limit the Dimensions visibility to a specific Camera in your scene. 
    - If no Camera is selected the Dimension will be visible in all Cameras
    - If a Camera is selected the Dimension will only be visible when that Camera is the [Active Camera](https://docs.blender.org/manual/en/dev/data_system/scenes/properties.html#scene)

#### Line Weight
- The Dimensions Line Weight

#### Distance 
- The Distance of the Dimension Text from the Objects or Vertices it's attached to.

#### Offset
- The offset distance from the ends of the Dimension line to the Vertex or Object it's attached to

#### Rotation
- Rotates the Dimension around the axis of its measurement

#### Font Size
- The Dimension font size.

#### Resolution
- The Dimension font resolution

#### Alignment 
- *Currently Not Implemented*

#### Position
- *Currently Not Implemented*

#### Flip Text X
- Flips text in the horizontal direction

#### Flip Text Y
- Flips text in the vertical direction

#### Arrow Start, End, & Size
- *Currently Not Implemented*

## Line Groups
![Documentation_Line Bar](https://user-images.githubusercontent.com/16860574/54566936-aa2e3880-49a8-11e9-8e65-5de5ea8cf32c.png)

#### Visibility (Cube Icon)
- Toggles the Line Groups visibility

#### Link Style (Link or Broken Link Icon)
- Toggles if this Line Group uses a Style

#### Settings (Gear Icon)
- Toggles the visibility of the Line Group Settings

#### Silhouette (Cube Outline Icon)
- Draws Line Group Behind Objects (inverts the Z Offset) 

#### Draw Hidden Lines(Cube with Dashed Lines Icon)
- This Line Group will still draw as dashed lines if it is behind another object.

#### Color
- Sets Line Group Color

#### Line Wight (Number)
- Set The Line Groups line weight

#### Delete (x Icon)
- Deletes the Line Group

## Line Group Settings
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/54567196-6982ef00-49a9-11e9-9a78-081ea3d86692.png">

#### Add Line (Edit Mode Only)
- Adds selected Edges to this Line Group

#### Remove Line (Edit Mode Only)
- Removes selected Edges from this Line Group

#### Line Wight
- Set The Line Groups line weight

#### Z Offset
- Tweaks the Line Groups Distance from the screen. Higher values move the Lines closer to the screen.
    - This is useful for adjusting Line Groups that don't appear to be drawing correctly (Jagged Edges Etc)
    - This Value in inverted when the Silhouette toggle is enabled, Higher values will move lines further backwards
    - *Note:* This value should be calculated automatically in future releases, but for now has to be set by the user.

#### Hidden Line Color (Only Available if Draw Hidden Lines is Enabled)
- Sets the color of hidden lines

#### Hidden Line Weight (Only Available if Draw Hidden Lines is Enabled)
- Sets the line weight of hidden lines

#### Dash Scale (Only Available if Draw Hidden Lines is Enabled)
- Changes the dash size of hidden lines. Larger values make smaller dashes

## Style Settings
<img align="right" width=300px src="https://user-images.githubusercontent.com/16860574/54567655-f0849700-49aa-11e9-9e78-e047062d4bf9.png">

Styles have a nearly identical user interface to their corresponding items. Style-able properties can be found in the items settings (Gear Icon). Some settings, like an Annotations Offset, or a Dimensions Distance are still set per item, even when using a style. 

## Rendering
MeasureIt-ARCH Render Settings can be found in the Render Panel of the Properties Editor. Currently this renders all MeasureIt-ARCH items to an image file which can be layered over blenders render in the compositor.

![Documentation_Compositing Setup](https://user-images.githubusercontent.com/16860574/54569745-5b859c00-49b2-11e9-9907-d2f153445772.png)



