Pigment.O is a color picker and mixer docker that abstracts color enabling it to work universally in any color space at the same time. And by being agnostic it can act regardless of the scale and maintain precision regardless of the color space the document favors.

It also comes bundled with Pigment.S that is a color channels docker which uses the same color management system to produce sample maps from documents. These samples can then be applied to the document as selection masks and converted to suit other purposes.

# Default State
![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_o_boot.png?raw=true)

On boot Pigment.O will look like this and pure black is selected with HSV panel and channels

![Picture](https://github.com/EyeOdin/Pigment.O/blob/master/pigment_o/PREVIEWS/pigment_s_boot.png?raw=true)

On boot Pigment.S will look like this and it looks empty because it requires document to generate maps

# Interface for Pigment.O
- **[Header](https://github.com/EyeOdin/Pigment.O/wiki/Header)** : Display active colors ( Display )
- **[Harmony](https://github.com/EyeOdin/Pigment.O/wiki/Harmony)** : Display harmony color ( Swatches and Spacing )
- **[Panel](https://github.com/EyeOdin/Pigment.O/wiki/Panel)** : Graphical user interface for colors ( Display, Selectors and Mixers )
- **[Channel](https://github.com/EyeOdin/Pigment.O/wiki/Channel)** : Select colors with precision ( Sliders and Values )
- **[Mixer](https://github.com/EyeOdin/Pigment.O/wiki/Mixer)** : Mix custom colors with precision ( Sliders and Pins )
- **[Pin](https://github.com/EyeOdin/Pigment.O/wiki/Pin)** : Save colors to mini palette ( Pins )
- **[History](https://github.com/EyeOdin/Pigment.O/wiki/History)** : List of previously active colors ( List )
- **[Mode](https://github.com/EyeOdin/Pigment.O/wiki/Mode)** : Connection type between Krita and Pigment.O
- **Fill Pixel** : Toggle for instant fill pixels with active color
- **Color Selection** : Select color range defined by the selection channel range
- **Settings** : Open Settings

# Interface for Pigment.S
- **Sample List** : Generated sample list
- **Sample Display** : Selected sample display
- **Mode** : Color space used sample generation
- **Generate** : Generate sample maps with the given color space
- **TIC Slider** : Total Ink Coverage value
- **TIC Value** : Total Ink Coverage value

# Settings
Various options that affect Pigment.O
- **Header** : Activate various sections of the UI ( Panels are always active )
- **Tab Option** : Options for the UI
- **Tab Color** : Options for the channels and color spaces
- **Tab System** : Options for the plugin