Mutables is a special variable that WinnetouJs uses to save small information next to the client. It has simple methods: setMutable and getMutable. No complication.

To use mutables we need to explicitly import winnetou.js from node_modules into our project.



```javascript
// Always import with the full relative path, even from node_modules, 
// so that our browser is able to interpret our 
// code without having to compile. 
// Always use the .js extension as well.
import { Winnetou } from "../node_modules/winnetoujs/src/winnetou.js";
```

## setMutable

```javascript
Winnetou.setMutable("user", "Guest");
```
SetMutable will save the variable "user" in the client's local memory, and it will always be available until the user clears the browser data. SetMutable can save a temporary value as well, to do this pass the parameter "localstorage" as false.

```javascript

function notPersistent() {
  let value = prompt("New value");
  Winnetou.setMutable("notPersistent", value, false);
}
```


