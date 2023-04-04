## modID (Deprecated, not required anymore in v1.5.6)

The ID of the mod adding the field.

## fieldID

The ID of the Field you are creating. This ID is used to access the data ingame.  
Since v1.5.6, IDs do not have to be unique anymore. In previous versions the CSV loading would merge them with IDs of other mods otherwise.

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

**Keycode**  
Creates a setting that can listen to a Keyboard input and save it. The value gets saved as an Int.  
The Keycodes are equivelant to the values found in java's ``Keyboard`` class

**Important**: lwjgl automaticly converts key's that it does not recognize to a Keycode of 0. Make sure to have your conditions check that the keys code is not 0. 

**Color**  
Creates a color picker with a slider and hex input field. Is saved as a hex value.

**Radio**  
Creates multiple choices, out of which only one can be selected, and can be retrieved as a String.  
The defaultValue selects which choice is selected by default, the secondaryValue creates the list of choices. 
Choices are seperated by comma, and spaces are automaticly trimmed.  

**Text**  
This type creates a Text row, with the defaultValue being the content of it. Used to put further context in to your Settings page.
Text can be highlighted by surrounding it like this: "I am highlighting [this]", causing "this" to be highlighted with the standard highlighting color.

**Header**  
This type creates a Header, with the defaultValue settings its name.

## defaultValue

The Default Value for the variable. This will be applied on the first load, or when the "Reset Settings" Button is pressed.  

## secondaryValue

Currently only used for radio buttons.

## fieldDescription

Text written in to this column will show up as the description below the name.

The description text can be highlighted by surrounding it like this: "I am highlighting [this]", causing "this" to be highlighted with the standard highlighting color.

Note: previously named "fieldTooltip". For compatibilities sake, both column names are allowed, but fieldDescription should be used.

## minValue

Sets a minimum size for a value, only applies to Ints and Doubles.
Will be set to a default value if nothing is entered.

## maxValue

Sets a maximum size for a value, only applies to Ints and Doubles.
Will be set to a default value if nothing is entered.

## tab

This column generates tabs. Any Empty row will be assigned to the "General" Tab, which also only gets created if there are empty rows.
Any Config under the same assigned Tab will be displayed under it together.

