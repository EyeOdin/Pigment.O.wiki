# Panel Mask

Panel Mask is a Mixer panel. Created to be a dynamic and mutable color mixing surface. Custom mask maps can be added and also shared. All Pin colors are organized in a layer system ( Foreground, Diffuse and Background ).

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/po_panel_mask_none.png)

![Picture](https://raw.githubusercontent.com/EyeOdin/Pigment.O/master/pigment_o/PREVIEWS/po_panel_mask_edit.png)

# Interaction

* **MASK** : Mask mixer section
    * **LMB** : Select dot color
    * **[PRESSURE] LMB** : Zoom panel with pressure scaling
    * **SHIFT + LMB** : Zoom panel at maximum size
    * **RMB** : Context menu
* **EDIT** : Edit mixer section
    * **Auto-Save Color** : Toggle auto-saving active color into pin color layer
    * **Pin Color** : Pin color of layer

# Context Menu

Right click on the Mask mixer section to access the following menu options.

* **Maps** : Select Mask set
    * **SPHERE** : Default sphere mask set
    * **USER** : Empty mask set. Users can edit this or use as a reference for new sets
* **Edit** : Toggle edit mixer
* **Reset** : Reset palette to default values of the set

# Pin Color

* **LMB + Drag_UP** : Pin color Apply
* **LMB + Drag_Down** : Pin color Save
* **ALT + LMB + Drag** : Pin alpha
* **RMB** : Pin color options
    * **APPLY** : Apply color as active color
    * **SAVE** : Save color from active color
    * **CLEAN** : Clean color to None
* **SHIFT + CTRL + ALT + LMB** : Clean color to None

# Variations

* **Harmony** : False
* **Wheel** : False
* **Space** : False
* **Analyse** : False