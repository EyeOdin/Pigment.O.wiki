# Introduction

Pigment.O Picker is a color picker and color managment tool. The color agnostic core allows compatibility between various color spaces regadless of the guiding color space and depth of the active document. This level of color abstraction allows for independant scalability.

Pigment.O Sampler can create Masks by sampling colors from the active Document, considering the current selection and transparency context.

Pigment.O also has a valid API if other plugins to use.

<br/>

# Interface

After installation the docker will present itself with Square in HSV for the Picker and Channels in RGB for the Sampler.

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pop_interface_1.png)
![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pos_interface_1.png)

And then the interface will be adjustable though the settings.

# Picker Interface

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pop_interface_2.png)

* **[Header](https://github.com/EyeOdin/Pigment.O/wiki/P_Header)** : Color display ( Foreground and Background )
* **[Harmony](https://github.com/EyeOdin/Pigment.O/wiki/P_Harmony)** : Harmony swatches ( Monochromatic, Complementary, Analagous, Triadic, Tetradic )
* **Panel** : Graphical interface ( Display, Selector, Mixer )
    * **[Display : Fill](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Fill)**
    * **[Selector : Square](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Square)**
    * **[Selector : Hue](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Hue)**
    * **[Selector : Gamut](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Gamut)**
    * **[Selector : Hexagon](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Hexagon)**
    * **[Selector : Luma](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Luma)**
    * **[Selector : Dot](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Dot)**
    * **[Mixer : Mask](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Mask)**
    * **[Mixer : Sample](https://github.com/EyeOdin/Pigment.O/wiki/P_Panel_Sample)**
* **[Channel](https://github.com/EyeOdin/Pigment.O/wiki/P_Channel)** : Linear interpolation ( Color Spaces, Kelvin, HEX, ΣSUM )
* **[Mixer](https://github.com/EyeOdin/Pigment.O/wiki/P_Mixer)** : Linear interpolation ( Pole, Linear )
* **[Pin](https://github.com/EyeOdin/Pigment.O/wiki/P_Pin)** : Pin colors
* **[History](https://github.com/EyeOdin/Pigment.O/wiki/P_History)** : History of colors selected
* **Mode** : Update cycle mode
    * **ON** : Read=True and Write=True
    * **WRITE** : Read=False and Write=True
    * **READ** : Read=True and Write=False ( for Krita troubleshooting with the **Log Viewer** docker )
    * **OFF** : Read=False and Write=False
* **Options** : Various operations
    * **Fill Pixel** : Fill pixels with active color
    * **Sample Screen** : Pick colors from the screen ( Canvas with Color correction )
* **Label** : Display edit information
* **Code** : Display numbers
    * **Hex Code** : Hex-code ( #hex6, #hex3, COLOR_SPACE( NUM1, NUM2, NUM3 ) )
    * **ΣSUM** : CMYK sum ( display only )
* **Settings** : Opens the settings dialog

<br/>

# Picker Settings

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pop_settings_option.png)

* **Header** : Toggle interface options for customization
    * **[Harmony](https://github.com/EyeOdin/Pigment.O/wiki/P_Harmony)** : Toggle Harmony
    * **[Channel](https://github.com/EyeOdin/Pigment.O/wiki/P_Channel)** : Toggle Channel
    * **[Mixer](https://github.com/EyeOdin/Pigment.O/wiki/P_Mixer)** : Toggle Mixer
    * **[Pin](https://github.com/EyeOdin/Pigment.O/wiki/P_Pin)** : Toggle Pin
    * **[History](https://github.com/EyeOdin/Pigment.O/wiki/P_History)** : Toggle History
* **[Tab Option](https://github.com/EyeOdin/Pigment.O/wiki/P_Tab_Option)** : General options
* **[Tab Color](https://github.com/EyeOdin/Pigment.O/wiki/P_Tab_Color)** : Color options
* **[Tab System](https://github.com/EyeOdin/Pigment.O/wiki/P_Tab_System)** : System options
* **[Manual](https://github.com/EyeOdin/Pigment.O/wiki)** : Link to the manual
* **[License](https://github.com/EyeOdin/Pigment.O/blob/master/LICENSE)** : Link to the license

<br/>

# Sampler Interface

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pos_interface_2.png)

* **Panel** : Graphical interface
* **Selection** : Channel selection ( Channel, Range )
* **Color Space** : Color space
* **Split Method** : Split method
    * **[Channel](https://github.com/EyeOdin/Pigment.O/wiki/S_Channel)** : Split colors with color space channels
    * **[Range](https://github.com/EyeOdin/Pigment.O/wiki/S_Range)** : Split colors with a custom color volume
* **Run** : Run script for the active document
* **Insert** : Insert local selection to the active document
* **Settings** : Opens the settings dialog

<br/>

# Sampler Settings

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/pos_settings.png)

* **[Tab System](https://github.com/EyeOdin/Pigment.O/wiki/S_Tab_System)** : System options
* **[Manual](https://github.com/EyeOdin/Pigment.O/wiki)** : Link to the manual
* **[License](https://github.com/EyeOdin/Pigment.O/blob/master/LICENSE)** : Link to the license

<br/>

# API - Aplication Programming Interface

Pigment.O Picker allows other plugins/scripts to make requests for color math transformations or apply colors into Krita using their color management process.

Import Pigment.O Picker
```python
import krita

pyid = "pykrita_pigment_o_picker_docker"
dockers = Krita.instance().dockers()
for d in dockers:
    if d.objectName() == pyid:
        pigment_o_picker = d
        break
```

API Commands
```python
kac         = pigment_o_picker.API_Request_FG( self )
kbc         = pigment_o_picker.API_Request_BG( self )
wheel       = pigment_o_picker.API_Request_Wheel_Space( self )
name        = pigment_o_picker.API_Color_Name( self, hex6 )
convert     = pigment_o_picker.API_Convert_Color( self, mode, var_1, var_2, var_3, var_4, color )
interpolate = pigment_o_picker.API_Color_Interpolate( self, mode, color_a, color_b, var_f )
cor         = pigment_o_picker.API_Input_Kelvin( self, kelvin )
cor         = pigment_o_picker.API_Input_Preview( self, mode, var_1, var_2, var_3, var_4 )
cor         = pigment_o_picker.API_Input_Apply( self, mode, var_1, var_2, var_3, var_4 )
report      = pigment_o_picker.API_Image_Analyse( self, qimage )
```

Input annotation
```
string     : hex6   : "#123456"
string     : mode   : "AAA", "RGB", "CMY", "CMYK", "RYB", "YUV", "HSV", "HSL", "HCY", "ARD", "XYZ", "XYY", "LAB", "LCH"
float      : var    : float with range of 0 - 1
dictionary : color  : Pigment.O color object ( can be requested )
QImage     : qimage : PyQt QImage object
```
