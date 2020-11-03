## Introduction

Configurable inputs are elements that can be associated with the repository, [activity](https://github.com/ExtensionEngine/tailor/wiki/1.3.-Configuring-activity-metadata), or content element entity in order to store additional data about the entity. They are extensible and can be installed as a plugin.

### Common configuration properties

* type - Input type; the `id` of the component being used to collect the data
* key - Property name that will be used to store input data, should be in `camelCase`
* label - Display label

```javascript
const exampleInput = {
  type: 'TEXTAREA',
  key: 'example',
  label: 'Example input'
};
```

### Validation
....

Pre-installed core inputs:
1. [Standard input](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#1-input)
2. [Text Area](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#2-text-area)
3. [Select](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#3-select)
4. [Checkbox](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#4-checkbox)
5. [Switch](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#5-switch)
6. [Date picker](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#6-date-picker)
7. [File upload](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#7-file-upload)
8. [HTML input](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#8-html-with-quill-editor)
9. [Color picker](https://github.com/ExtensionEngine/tailor/wiki/Configurable-inputs/#9-color-picker)

# 1. Input

#### Code example

```JSON
meta: [{
    "key": "inputKey",
    "type": "INPUT",
    "label": "Input field",
    "placeholder": "Click to add...",
    "validate": {
        "rules": {
            "required": false,
            "max": 250
        }
    }
}]
```

## Preview

![Input](./images/1.3.-Configuring-activity-metadata/input.png)

# 2. Text Area

## Code example

```JSON
meta: [{
    "key": "textareaKey",
    "type": "TEXTAREA",
    "label": "Description",
    "placeholder": "Click to add...",
    "validate": {
        "rules": {
            "required": false,
            "max": 250,
            "min": 5
        } 
    }
}]
```

## Preview

![Text area](./images/1.3.-Configuring-activity-metadata/textarea.png)

# 3. Select

To enable multiselect change the multiple prop to true.

## Code example

```JSON
meta: [{
    "key": "selectKey",
    "type": "SELECT",
    "label": "Select From List",
    "multiple": false,
    "options": [{
      "label": "selection 1",
      "value": 5
    }, {
      "label": "selection 2",
      "value": 10
    }, {
      "label": "selection 3",
      "value": 15
    }, 
    {
      "label": "Advocate",
      "value": 20,
      "img": "https://s3.amazonaws.com/gol-badges/advocate.svg"
    }, 
    {
      "label": "Ally",
      "value": 25,
      "img": "https://s3.amazonaws.com/gol-badges/ally.svg"
    }, 
    {
      "label": "Coach",
      "value": 30,
      "img": "https://s3.amazonaws.com/gol-badges/coach.svg"
    },
    {
      "label": "Leveling Up",
      "value": 35,
      "img": "https://s3.amazonaws.com/gol-badges/leveling_up.svg"
    }]
}]
```

## Preview

![Select](./images/1.3.-Configuring-activity-metadata/select.gif)

# 4. Checkbox

## Code example

```JSON
meta: [{
    "key": "checkboxKey",
    "type": "CHECKBOX",
    "label": "Generic checkbox label",
    "description": "Description for a checkbox"
}]
```

## Preview

![Checkbox](./images/1.3.-Configuring-activity-metadata/checkbox.png)

# 5. Switch

## Code example

```JSON
meta: [{
    "key": "switchKey",
    "type": "SWITCH",
    "label": "Generic switch label",
    "description": "Description for a switch"
}]
```

## Preview

![Switch](./images/1.3.-Configuring-activity-metadata/switch.png)

# 6. Date Picker

Note: to disable time picker, change hideTime prop to false

## Code example

```JSON
meta: [{
    "key": "datePicker",
    "type": "DATETIME",
    "label": "date picker",
    "hideTime": false
}]
```

## Preview

![Date picker](./images/1.3.-Configuring-activity-metadata/datepicker.png)

# 7. File upload

## Code example

```JSON
meta: [{
    "key": "file",
    "type": "FILE",
    "label": "File Upload",
    "placeholder": "Click to add...",
    "validate": {
        "rules": {
            "ext": [
                "pdf",
                "xlsx",
                "mp3",
                "ogg",
                "wma",
                "rar",
                "tar.gz",
                "7z",
                "zip",
                "jpg",
                "jpeg",
                "png",
                "xml",
                "tar"
            ]
        }
    }
}]
```

## Preview

![File upload](./images/1.3.-Configuring-activity-metadata/file-upload.png)

# 8. HTML with Quill editor

## Code example

```JSON
meta: [{
    "key": "html",
    "type": "HTML",
    "label": "html with quill"
}]
```

## Preview

![HTML Quill](./images/1.3.-Configuring-activity-metadata/html-quill.png)

# 9. Color picker

## Code example

```JSON
meta: [{
    "key": "colorKey",
    "type": "COLOR",
    "label": "Pick a color"
}]
```

## Preview

![Color picker](./images/1.3.-Configuring-activity-metadata/color-picker.png)