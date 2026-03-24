# Mixer

Mixers are sliders that mix colors from a Pin color to another Pin color. All mixing sliders respect the mixing color space mode selected.

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/picker_mixer.png)

# Kelvin Mixer

This dynamic color mixer uses the last canvas color ( middle ) to mix with Kelvin temperature tones ( Warm, Cold ). Because it is dynamic, color picking from the canvas will reset the slider to the middle as the mix changed.

# Pole Mixer

This dynamic mixer uses the last canvas color ( middle ) to mix with two custom Pin colors ( Left, Right ). Because it is dynamic, color picking from the canvas will reset the slider to the middle as the mix changed.

# Linear Mixer

This static mixer generates a simple gradient from two custom Pin colors ( Left, Right ).

# Slider Interaction

* **LMB** : Select a value
* **SHIFT + LMB** : Set value to half
* **CTRL + LMB** : Snap to nearby mark
* **ALT + LMB ( Drag )** : Select amount of marks
* **ALT + LMB x2** : Reset amount of marks
* **RMB** : Toggle auto snap to marks

# Pin Interaction

* **LMB ( Swipe Up )** : Apply pin color to Krita
* **LMB ( Swipe Down )** : Save active color to pin
* **RMB** : Pin menu
    * **APPLY** : Apply pin color to Krita
    * **SAVE** : Save active color to pin
    * **CLEAN** : Clean pin color
* **SHIFT + CTRL + ALT + LMB** : Clean pin color

# Settings

Check [Tab Interface](https://github.com/EyeOdin/Pigment.O/wiki/Picker_Tab_Interface) in the Settings.
