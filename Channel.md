Collection of color spaces sliders and values for precise editing.

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_channel.png?raw=true)

# Interaction
- **LMB** : Select value amount
- **Ctrl + LMB** : Snap to nearby division point
- **Alt + LMB drag** : Select amount of division points
- **Alt + LMBx2** : Reset amount of division points
- **Shift + Ctrl + Alt + LMB** : Reset range ( Selection only )

# Settings
Select the COLOR tab for all channels settings
- **Space** : Color space options
    - **Show** : Display the given color space sliders and values
    - **Range** : Maximum value for the given color space
    - **Reset** : Reset the range value for the given color space according to the active document
- **Format** : Display options
    - **Render Hue Shine** : Hue channels only display pure hue
    - **Display Values** : Display labels and numerical values
    - **HEX Copy Paste** : Quickly copy or paste HEX values to use in other applications
        - **Hover In** : Paste the color for the clipboard
        - **Hover Out** : Copy the Hex code to the clipboard
- **Reference** : Color information
    - **Name** : Displays the color name if available and clicking will copy the name to the clipboard
    - **Closest** : From the active color select the closest color with a name
    - **Kelvin** : Display the illumination class given the Kelvin value
- **Shortcut** : Key options
    - **Keys** : Select the color space channel driving the given key shortcut pair
    - **Factor** : Value multiplier to the key change

# Color Spaces
A, RGB, CMY, CMYK, RYB, YUV, HSV, HSL, HSY, ARD, XYZ, XYY, LAB, LCH

# Non Color
- **Kelvin** : Color temperature
- **Selection** : Selection range for the given color space
- **Hex** : Color in Hex format
- **ΣSUM** : Color total ink coverage value

# Locks
Locks are modifiers to the basic behavior of channels and can be activated by clicking labels or through actions
- **Lock CMYK** : Maintains the value of key constant during conversions
- **Lock Kelvin** : Toggles between two states ( reference = `Settings > Tab Color > Reference > Kelvin` )
    - **Color with Temperature** : Active color is influenced by the kelvin modifier ( 6500k = neutral value )
    - **Light Color** : Color of light measured by kelvin