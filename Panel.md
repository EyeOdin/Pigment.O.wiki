Panels are the graphical user interface that are separated in various modes ( Display, Selectors and Mixers ). Panels have interconnected options ( Wheel Mode, Wheel Space and Analyse Display ) with a non linear relationship. Color representation will shift with the active document model ( RGB or CMYK ).

## Fill
Fill is a display.
A solid block of color that can be used as a support display for Krita's active color.
It has no interaction.

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_fill.png?raw=true" width="300">

## Square
Square is a selector.
Basic display of the color wheel and used as a sub-panel for Hue.
Displays wheel space ( HSV, HSL, HSY and ARD ).

- **LMB** : Select color
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **Ctrl + LMB** : Change the third axis ( Hue )
- **Alt + LMB** : Select pin
- **Alt + RMB** : Edit pin

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_square.png?raw=true" width="300">

## Hue
Hue is a selector.
The hue wheel has a switchable sub-panel with the context menu.
Wheel mode affects it's internal spacing.
During Harmony more angles will be displayed.

- **LMB** : Select angle
- **Shift + LMB** : Snap to base one angles
- **Ctrl + LMB** : Snap to base five angles
- **RMB** : Context menu

Context menu
- **None** : No sub-panel ( None )
- **Triangle** : Triangle shaped sub-panel ( HSL only )
- **Square** : Square shaped sub-panel ( Wheel Space )
- **Diamond** : Diamond shaped sub-panel ( HSL only )

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hue_square.png?raw=true" width="300">

## Gamut
Gamut is a selector.
The gamut wheel has a switchable mask with the context menu.
Wheel mode affects it's internal spacing and wheel space affects the color space used.
During Harmony more angles will be displayed.

- **LMB** : Select color ( Position and Angle )
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **Ctrl + LMB** : Change the third axis ( Value, Lightens, Luma or Depth )
- **Alt + LMB** : Select pin / Select mask point
- **Alt + RMB** : Edit pin / Edit mask point
- **Shift + Ctrl + Alt + LMB drag** : Rotate all mask points
- **RMB** : Context menu

Context menu
- **None** : No mask active ( None )
- **Triangle** : Triangular shaped mask ( 3 points )
- **Square** : Square shaped mask ( 4 points )
- **Circle** : Circular shaped mask ( 4 points )
- **2 Circle** : Two masks in a shape of a circle ( 8 points )
- **3 Pie** : Three masks in a shape of a pie ( 6 points )
- **Reset** : Resets the currently active mask

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_gamut.png?raw=true" width="300">

## Hexagon
Hexagon is a selector.
Representation of a RGB cube slice.
Works with ARD color space only.
During Harmony more angles will be displayed.

- **LMB** : Select color
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **Ctrl + LMB** : Change the third axis ( Depth )
- **Alt + LMB** : Select pin
- **Alt + RMB** : Edit pin

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hexagon.png?raw=true" width="300">

## Luma
Luma is a selector.
Works with YUV color space only.
The middle cross represents the neutral gray point.
The hexagon is the edge of primary and secondary colors in HSV.
During Harmony more angles will be displayed.

- **LMB** : Select color
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **Ctrl + LMB** : Change the third axis ( Luma )
- **Alt + LMB** : Select pin
- **Alt + RMB** : Edit pin

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_luma.png?raw=true" width="300">

## Dot
Dot is a mixer.
Idealized for skin tone mixing.
Defaults to the Anders Zorn skin palette.

- **LMB** : Select color
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **RMB** : Context menu

Context menu
- **Interpolation** : Color space used for interpolation
- **Dimension** : Dot panel matrix size
- **Edit** : Display pin colors used for mixing and swap order option
    - **LMB hold and drag up** : Apply the current pin color as an active color
    - **LMB hold and drag down** : Save the current active color to the pin
    - **Ctrl + Shift + Alt + LMB** : Clean the pin color that was saved
    - **RMB** : Pin context menu ( Apply, Save and Clean )
- **Zorn Palette** : Reset into default color palette ( Yellow Ochre, Cadmium Red, Titanium White and Ivory Black )

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_dot.png?raw=true" width="300">

## Mask
Mask is a mixer.
Created to be a dynamic and mutable color mixing surface.
Custom mask maps can be added and also shared.

- **LMB** : Select color
- **Shift + LMB** : Zoom color
- **Pen Pressure** : Zoom color
- **RMB** : Context menu

Context menu
- **Maps** : Select the active masks ( SPHERE or USER )
    - **SPHERE** : Default color mixing surface of this mode
    - **USER** : Empty masks meant for user editing and experimentation
- **Edit** : Display pin colors used for mixing
    - **Checkbox** : auto selects and saves the active color to the corresponding pin
    - **LMB hold and drag up** : Apply the current pin color as an active color
    - **LMB hold and drag down** : Save the current active color to the pin
    - **Ctrl + Shift + Alt + LMB** : Clean the pin color that was saved
    - **RMB** : Pin context menu ( Apply, Save and Clean )
    - **Alt + LMB drag** : Changes the pin alpha value
- **Reset** : Reset into default color palette contained inside `color.eo` ( text file )

Creating your own maps
- Within the plugin installation folder there is a `MASK` folder that contains the mask maps
- The maps are loaded during boot and can be edited during runtime
- New mixing surfaces can be added by users by duplicating one of the folders inside
- The pin colors in the UI are organized in the same order as the mask maps layers ( Front, Diffuse and Back )

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_mask.png?raw=true" width="300">
