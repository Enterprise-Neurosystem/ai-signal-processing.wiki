## Introduction
The toolkit lets the developer define a custom model through the use of a JavaScript file that can then be referenced by the [command lines tools](Command-Line-Tools) using
the `-model jsfile:yourmodel.js` option.  For example

```bash
train -model yourmodel.js -label yourlabel -sounds yoursounddir
```
Use the `ls-models` tool for a specific model tool to provide an starting point for defining your own model
```
ls-models lpknn > mylpknn.js
```