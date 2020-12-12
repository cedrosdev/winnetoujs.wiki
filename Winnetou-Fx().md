The WinnetouJs fx method makes it possible to call functions from the onclick of the constructos, making a function that previously would be privated of a class become accessible from the html of the construct, since it is impossible to access class methods from the html inline onclick.

This method always returns the function name randomly generated in the form of a string added with parentheses.

```javascript

let myFunction = Winnetou.fx(()=>{

  console.log(this.userName)

});

```

To use in constructos do follow:

```html
<winnetou description="description">
  <div
    id="[[post]]"
    onclick="{{action}}"
    style="
      border: 2px solid #ccc;
      padding: 10px;
      border-radius: 5px;
      width: 200px;
      cursor: pointer;
    "
  >
    <h1>{{name}}</h1>
    <h2>{{status}}</h2>
    <p>{{message}}</p>
    <i>{{likes}} Likes</i>
  </div>
</winnetou>

```

```javascript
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
```

Or use variable to clean code.

```javascript
post(
    {
      likes: c,
      message: "Sou um post" + c,
      name: "Peterson Silva",
      status: {
        mutable: status,
      },
      action: myFunction,
    },
    { identifier: c }
  ).create("#app");
```

## Stop Propagation

In order to stop propagation, do follow:

```javascript
window['event'].stopPropagation()
```
