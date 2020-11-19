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

## GetMutable

```javascript

let user = Winnetou.getMutable("user");
console.log(user);

```

GetMutable gets the mutable value.

# Constructos State Management

Constructs can use mutables in their elements to render information. Any construct that uses a mutable will be repainted when the mutable is changed.

**Be aware of the fact that setMutable changes the construct id, so all event handlers associated with the element will lose their function. To avoid this, always use the "identifier" option in the constructo that will use one or more mutables.**

To make a construct use a mutable, pass an object with the mutable parameter to the element.

```javascript
Winnetou.setMutable("user", "Guest");
div({ text: { mutable: "user" } },{identifier:'user'}).create("#app"); 
// div is shown "Guest"
```

Now if we use setMutable to change the mutable user our div will change its value automatically.

```javascript
Winnetou.setMutable("user", "StarLord");
// now div id shown "StarLord"
```

Now let's see how WinnetouJs handles DOM with Select method. Let's move on.





























