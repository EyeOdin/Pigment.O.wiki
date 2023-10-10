Panels are the graphical interface to select colors that are separated in various modes. Panels have interconnected options like wheel mode and wheel space and analyse display. Selecting a RGB or a a CMYK document will also shift it's colors.

## Fill
Fill is a solid block of color. This can be used as a support display for Krita's active color. It has no interaction.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_fill.png?raw=true)

## Square
Square is a basic display of color wheel space, having the options of HSV, HSL, HSY and ARD. 3rd axis is Hue.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_square.png?raw=true)

## Hue
An empty wheel that can change hue the wheel mode spacing ( Digital or Analog ) and in the wheel space ( HSV, HSL, HSY and ARD ) selected. Context menu allows to change the sub-panel display ( None, Triangle, Square and Diamond ). There are some restrictions considering which sub-panel is chosen. When Triangle or Diamond is selected wheel space will be HSL. During Harmony it will display more cursors.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hue_triangle.png?raw=true)
![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hue_square.png?raw=true)
![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hue_diamond.png?raw=true)

## Gamut
A wheel that displays the wheel mode spacing ( Digital or Analog ) and in the wheel space ( HSV, HSL, HSY and ARD ) selected. Context Menu allows to the gamut mask or reset it. The cursor is composed of two sections a circle for position and a line for the angle. During Harmony it will display more cursors.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_gamut.png?raw=true)

## Hexagon
A representation of a slice of the RGB cube and due to it has no variation. Has it's own color space and is more easily accessed by using ARD. 3rd Axis is Depth.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_hexagon.png?raw=true)

## Luma
The display of the YUV color space and due to it has no variation. The middle cross displays the neutral gray point in the panel and the hexagon shape indicates the most saturated points. 3rd Axis is Luma.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_luma.png?raw=true)

## Dot
Not a color picker but instead a color mixer. Dot is intended to mix colors for skin so by default has the Andrs Zorn color pallet. The context menu will give you access to the color interpolation method, the dimension of the dot panel, Edit panel to change colors and the Reset to revert all back.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_dot.png?raw=true)

## Mask
Not a color picker but instead a color mixer and note that this is not a 3D object. Mask is intended as a way to create complex shapes and gradients to Mix colors. By default a sphere is provided but any user can add as many mask objects desired given they respect the folder structure. The context menu will give you access to the mask object, Edit panel to change colors and alpha and the Reset to revert all back.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_panel_mask.png?raw=true)