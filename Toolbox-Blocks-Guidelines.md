<!-- # S4D︱Wiki︱Web-Application﹣Toolbox﹣Blocks︱Guidelines -->

Welcome to the S4D Web-Application Toolbox Blocks Guidelines Wiki!  
It is about every source-coding documentation about the Web-Application Toolbox Blocks Guidelines

***

## Drop-downs

### Export

#### Problematic Behavior

Though you can put the export code in the drop-down data array, it couldn't contain newlines (including `\n`) without causing the drop-down option to not be saved correctly.

#### Alternative

Use
```js
switch (dropdown_value) {
  case (value1) :
    // first multiline export code
    break;
  case (value2) :
    // second multiline export code
    break;
  default :
    // error: missing export code
}
```
