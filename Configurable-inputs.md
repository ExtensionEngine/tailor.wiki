# Introduction

Configurable inputs are meta elements that can be added to activity, teaching element and repository. Core meta elements are listed below, but custom meta element may be added as an extension.

![Sidebar](./images/1.3.-Configuring-activity-metadata/activity-sidebar.png)

# 1. Input

## Code example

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

# 3. Checkbox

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

# 4. Switch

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

# 5. Color picker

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

# 6. Select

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

![Select](./images/1.3.-Configuring-activity-metadata/SelectGif.gif)

# 7. Date Picker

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

![Date picker](./images/1.3.-Configuring-activity-metadata/dateTime.png)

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

# 9. File upload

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
