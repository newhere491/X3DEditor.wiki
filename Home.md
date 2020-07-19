# Sq3DEditor::Create3D

## info
`type` function

**paramaters**

_String_ Element ID

**Syntax**

```javascript
Sq3DEditor.Create3D(ElementID)
```

## Usage
Create the element you want to convert to 3D and call the class
```javascript
    UI.Label({
        id = "newLabelID"  
        Text = "Testing out 3D" 
        FontSize = 100
    })
    Sq3DEditor.Create3D("newLabelID");
```