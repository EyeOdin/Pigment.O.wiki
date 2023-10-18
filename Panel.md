Panels are the graphical interface to select colors that are separated in various modes. Panels have interconnected options like `wheel mode` and `wheel space` and `analyse display`. Display will shift colors according to the document model ( RGB or CMYK ).

## Fill
Fill is a display. A solid block of color that can be used as a support display for Krita's active color. It has no interaction.

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_fill.png?raw=true" width="300">

## Square
Square is a selector. Basic display of the color wheel and used as a sub-panel for Hue. Displays ( HSV, HSL, HSY and ARD ). Third axis is Hue.

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_square.png?raw=true" width="300">

## Hue
Hue is a selector. An empty wheel that can change display of the sub-panel with the context menu ( None, Triangle, Square, Diamond ).
From the settings it can change the spacing with `wheel mode` ( Digital or Analog ) and the model with `wheel space` ( HSV, HSL, HSY and ARD ).
Note that the sub-panels Triangle and Diamond work exclusively in HSL.
During Harmony more angles will be displayed. Third axis of the sub-panel is Hue.

- **Shift + LMB** : Snap to base one angles
- **Ctrl + LMB** : Snap to base five angles

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hue_square.png?raw=true" width="300">

## Gamut
Gamut is a selector. A wheel that can change the type of mask with the context menu ( None, Triangle, Square, Circle, 2 Circle, 3 Pie and Reset ).
From the settings it can change the spacing with `wheel mode` ( Digital or Analog ) and the model with `wheel space` ( HSV, HSL, HSY and ARD ).
During Harmony more angles will be displayed. Third axis is Value, Lightens, Luma or Depth.

- **Alt + LMB** : Snaps to mask point
- **Alt + RMB** : Moves mask point
- **Shift + Ctrl + Alt + LMB drag** : Rotate the mask

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_gamut.png?raw=true" width="300">

## Hexagon
Hexagon is a selector. It is a representation of a slice of the RGB cube. It has it's own color space accessed with ARD.
Third axis is Depth.

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hexagon.png?raw=true" width="300">

## Luma
Luma is a selector. It is a variation of Square and it works only in YUV.
The middle cross represents the neutral gray point. The hexagon represents the most saturated points of primary and secondary colors.
Third axis is Luma.

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_luma.png?raw=true" width="300">

## Dot
Dot is a mixer. Created to mix skin tones so it comes by default with the Anders Zorn palette ( Yellow Ochre, Cadmium Red, Titanium White and Ivory Black ). Through the context menu you can change more options.

- **Interpolation** : Change the color space used for the interpolation
- **Dimension** : Select the dot panel size
- **Edit** : Open the pins that hold the colors that are being mixed
- **Zorn Palette** : Reset to the default color palette

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_dot.png?raw=true" width="300">

## Mask
Mask is a mixer. Created to be a dynamic and mutable color mixing surface. New surfaces can be created by users and shared.
On the plugins installation folder there is a `MASK` folder that contains the collections of masks and during boot they are loaded up and the files can be edited during Krita runtime and displayed.
The pins are organized in the same order as the masks like layers ( Front, Diffuse and Back ).

Through the context menu you can change more options
- **Maps** : Select the collection of maps to be active
- **Edit** : Open the pins that hold the colors that are being mixed
    - **Checkbox** : auto saves the active color to the corresponding pin
    - **Alt + LMB drag** : Changes the pin alpha value
- **Reset** : Reset to the collections default colors contained in the `color.eo` file

<img src="https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_mask.png?raw=true" width="300">