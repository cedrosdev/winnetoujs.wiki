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

