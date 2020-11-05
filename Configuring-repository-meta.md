# Introduction

Configurable inputs may be added to a repository level by placing the meta array(inside the scheme) and then adding the configurable inputs in the meta array.

# Code example

```javascript
meta: [{
  key: 'switch1',
  type: 'SWITCH',
  label: 'Inactive'
  }, {
  key: 'description',
  type: 'TEXTAREA',
  label: 'Description',
  placeholder: 'Click to add...',
  validate: {
    rules: {
      max: 250
    }
  }
}]
```