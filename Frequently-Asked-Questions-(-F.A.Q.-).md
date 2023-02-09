
## Why does Pigment.O not even boot?
For Linux users your probably missing the "PyQt5-SVG" module on your system.
The "Load Previous Session Settings" can cause a index mismatch on certain cases, for that case you need to head to the "kritarc" file and delete Pigment.O's indexes for a default state load.
<br/>

## Why using any Slider or Panel causes a huge Slowdown?
The most noticeable culprit for this situation is Linux's version of PyQt5 on how it handles Signals.
If your in this situation I recommend changing Pigment.O to "Sync > P>K" (so it only sends signals and not check Krita) and or activating "Performance > Release" (so it does not flood Krita with inputs).
<br/>

## Why does Krita periodically lags out every second with Pigment.O active?
The cause of that is Pigment.O's periodic pulse to check any color changes within Krita. If your in this situation change the switch to "P>K" or any other Performance option that is most suited for your case.
Also you can adjust this delta time pulse to be faster(low values) or slower(high values) or disabled(anything less than 1) by changing the "check_timer" variable inside the pigment_o_docker.py file. 1000ms = 1second.
<br/>

## Why does Pigment.O change Color values right after I choose one?
This behavior is certainly odd but ensures stability within Pigment.O's cyle, since it operates in multiple color spaces at the same time.
<br/>

I will explain 2 cases where this happens in 8 bit depth scenario where it happens often:
1) Imagine your in a RGB document and you set the value 120.50 in the Red channel. This value does not really exist per-say but exists within, since RGB works in integer values so what you actually apply is the value 120 since that color ranges from 120.00 up too 120.99. After the color you choose is placed in Krita, Pigment.O checks the color that is currently active in Krita with it's periodical check and it reads 120, since 120.00 is different than 120.50 it adjusts itself to the current color changing the selected value.
2) The other case is when your working in another color space like HSV or HSL. What happens is similar but with a extra step. Imagine you set the HSV Color of (120,120,120), that is immediately converted into RGB and applied to Krita, most conversions if not all will output a float value so what is applied is the integer value that contains it. For that reason after the check the RGB channels will round out all decimal values to zero and your HSV color will be set to corresponding color of (120,123.25,120).
<br/>

Thus concluding that even though the value changes, it changes to the correct values of the color you choose in its containing color space and for the case of HSV and HSL they are contained by RGB.
It may feel weird but knowing why it does it, should improve confidence on it's behavior.
<br/>

## Why can't I work with percentual values?
Well you actually can, Pigment.O is actually Agnostic over color scaling. However these values are not adjustable to ensure best case scenario by default for all users.
<br/>

## What is this about Pigment.O being Agnostic?
Pigment.O is independent of any color scale on all color spaces.
Noticeable cases of need:
- Wanting to work in percentual values, from 0 to 100.
- HSV and HSL is a case where the color scale is wrong but works better as it is given. Normally HSV/HSL is (360,100,100) unlike what is used (360,255,255) but the fact is that you loose more colors during conversions if you use the Standard.
- 16 bit integer color depth is a case where color ranges from 0 to 65535. Pigment.O is by default set to work on 8 bit so you need to change it if you want to work on higher bit depths.
- 16 and 32 bit float color depth is a case where it ranges from 0 to 1. This range is how Pigment.O works internally and then it is scaled up, but this range should not be used due to some widgets behavior that mess up decimal values by rounding them out and so a 0 to 100 range should be used instead.
To use this hidden feature go to the pigment_o_docker.py file and you can change the variables k_AAA, k_RGB, k_HUE, k_SVL, k_CMYK and others as needed.
This however will not affect the HEX color conversion unless by explicitly changing the variables hexAAA, hexRGB, hexCMYK however this is not recommended and is marked as such with the comment "# DO NOT TOUCH !" as it is a convention to communicate colors on the web and in between applications.
<br/>

## Can I change/add my own Objects?
Yes you can.
Go to the "OBJECT" folder inside the Pigment.O installation folder and edit/replace the maps inside the USER folder.
The Maps are separated in 3 categories: Diffuse(D), BackGround(BG) and ForeGround(FG).
Diffuse is the object itself, which ranges from D1(lowest) to D6(topmost) layers.
BackGround are the effects behind the Object such as BackGround, Shadow and AO(ground), which ranges from BG1(lowest) to BG3(topmost) layers. All BackGround Layers are Under all other layer sets.
ForeGround are the effects over/above the Object such as AO(object) and Specularity(Tint and Direct), which ranges from FG1(lowest) to FG3(topmost) layers. All ForeGround Layers are Above all other layer sets.
Also if you make a good mask for a material or other send me word and I can consider it to be added.
<br/>

## Pigment.O stopped updating the current active color
If there is no ulterior reason for the plugin to not work ( like code tampering or a Krita update that breaks compatibility ) the reason would be most likely reason is that your have "Color Harmonies" or a "Lock" active. Deactivate them to resume the update cycle as normal. This happens so a Krita color change does not break your currently selected colors or restrictions.
<br/>