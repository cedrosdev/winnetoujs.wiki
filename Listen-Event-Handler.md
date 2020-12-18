The listen method is just a simplifier of javascript's native addEventListener.

Unlike "on" and "click" that were discontinued from version 1.7, "listen" does not add the event to the document, but to the selector, so be careful to create your constructo or element before using the Listen method.

In mobile devices, click event will be automatic replaced by "touchstart". 


```javascript
  Winnetou.listen("click", t21.ids.teste21, ev => {
    console.log("click on main div");
  });
  Winnetou.listen("click", t21.ids.secondary, e => {
    e.stopPropagation();
    console.log("click on secondary");
  });
```

## Get attr

Use `Winnetou.select(e.target)` :

```javascript
  emojisListener() {
    Winnetou.listen(
      "click",
      `#${this.chat.ids.emojis} span`,
      emoji => {
        console.log("emoji :>> ", emoji.target);
        let val = Winnetou.select(emoji.target).getAttr("data-emoji");

        Winnetou.select(this.chat.ids.input).setVal(
          Winnetou.select(this.chat.ids.input).getVal() + " " + val
        );
      }
    );
  }
```

