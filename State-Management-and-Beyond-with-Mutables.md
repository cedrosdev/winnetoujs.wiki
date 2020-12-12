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

Constructs can use mutables in their elements to render information. Any constructo that uses a mutable will be repainted when the mutable is changed.

**Be aware of the fact that setMutable changes the constructo id, so all event handlers associated (Winnetou.listen) with the element will lose their function. To avoid this, always use the "identifier" option in the constructo that will use one or more mutables.** In Winnetou.fx scenarios, you are not required to use a identifier anymore.

To make a constructo use a mutable, pass an object with the mutable parameter to the element.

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

# PSM Native: initMutable

The initMutable method is the native result of PSM - Principle of Single Mutation.

It was implemented to help us create mutables in dynamic scenarios, where each added constructo has its own mutable associated, so that we can individually control this mutable as we wish.

To use do follow:

```javascript

/**
* Unlike setMutable, initMutable does not need the name parameter, 
* as it will return a random name for the associated variable.
*/
let state = Winnetou.initMutable("offline");

```

Remember that initMutable will always create a mutable in `notPersistent` mode.

Complete example:

```javascript

for (let c = 0; c < 10; c++) {
  //

  let status = Winnetou.initMutable("offline");

  post(
    {
      likes: c,
      message: "Sou um post" + c,
      name: "Peterson Silva",
      status: {
        mutable: status,
      },
      action: Winnetou.fx(() => {
        Winnetou.setMutable(status, "Online");
      }),
    },
    { identifier: c }
  ).create("#app");

  // -----------------------
}

``` 































