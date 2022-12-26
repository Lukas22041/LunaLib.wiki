## modID

The ID of the mod adding the field.

## fieldID

The ID of the Field you are creating. This ID is used to access the data ingame.  
It is good practice to include the a unique identifier, like a modID in front of the field name, to avoid having conflicts with other mods.  

## fieldName

The Display name of the Variable

## fieldType

The Field Type decides what kind of UI Element will get displayed for your variable, and as what it will be saved.  
The Different FieldTypes are: 
 
**Int**  
Creates a field for an Integer value, the Textfield only accepts whole Numbers.

**Double**  
Creates a field for a Double, the Textfield only accepts whole Numbers and a single Decimal dot (.)

**String**  
Creates a text field that accepts any character, and gets saved as a String.

**Boolean**  
Creates a button, if the button is checked, it returns true, if not, it saves as false.

**Enum**  
Creates a button that opens a selection for a preset of options. Gets saved as a String.  
The Presets are set by comma-separated values in the defaultValue column, with the first value before the first comma being the default Value for the Setting.

**Keycode**  
Creates a setting that can listen to a Keyboard input and save it. The value gets saved as an Int.  
The Keycodes are equivelant to the values found in java's ``Keyboard`` class

**Important**: lwjgl automaticly converts key's that it does not recognize to a Keycode of 0. Make sure to have your conditions check that the keys code is not 0. 


**Color**  
Creates a setting that lets users pick a color using RGBA values. The default value needs to be an RGBA value seperated by commas, like this:  
R, G, B, A

**Text**  
This type creates a Text row, with the defaultValue being the content of it. Used to put further context in to your Settings page.

**Header**  
This type creates a Header, with the defaultValue settings its name.

## defaultValue

The Default Value for the variable. This will be applied on the first load, or when the "Reset Settings" Button is pressed.  
Has to be a number for Ints and Doubles, Any Kind of text for Strings, true or false for Booleans, and a comma-separated List of Text for Enums

## fieldTooltip

Text written in to this column will show up on the Tooltip that pops up when hovering over a setting.

## minValue

Sets a minimum size for a value, only applies to Ints and Doubles.
Will be set to a default value if nothing is entered.

## maxValue

Sets a maximum size for a value, only applies to Ints and Doubles.
Will be set to a default value if nothing is entered.

## tags

Tags are seperated by comma, and trailing whitespaces are automaticly removed.

**spacing:**  
The ``spacing:`` tag lets you change how much space a setting takes up. If you want some longer text for example, you can enter ``spacing:3``, which gives you a row that is 3 times larger than the standard size. If you want a very small row, you can input ``spacing:0.5``. Its recommended to not go below 0.5, and Enums should preferably stay at default or larger.

**noBorder:**   
The ``noBorder`` tag will remove the top and bottom border around a Setting.

**noHighlight:**  
The ``noHighlight`` tag causes there to be no mouse-over highlight over a Setting.


