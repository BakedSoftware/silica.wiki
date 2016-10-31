## Watchers

These can observe function output or variable/model values and fire when a change occurs. The function executed will have its context set to an instance of the controller.

```
ControllerName extends Silica.Controllers.Base {
    // controller code

    loadPageData() {
        ...
    }
}

ControllerName.watchers = {
    "A.Page" : function() {
        console.log("Page has changed!");
        this.loadPageData();
    }
}

export default ControllerName;
```