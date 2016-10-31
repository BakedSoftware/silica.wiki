## Watchers

These can observe function output or variable/model valuesand fire when a change occurs.

```
ControllerName extends Silica.Controllers.Base {

}

ControllerName.watchers = {
    "A.Page" : function() {
        console.log("Page has changed!");
    }
}

export default ControllerName;
```