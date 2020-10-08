There are some practices already tried by the WinnetouJs developer community and here we gather some good practices and shortcuts created by users of our framework.

# PSM - Principle of single mutation.

This pattern guides us to create two methods within our classes whenever we use the `new Class` constructor to create constructos.

```javascript

class Make{

  constructor() {
    this.id = Date.now();
  }

  set(mutable, value) {
    let m = mutable + this.id;
    Winnetou.setMutable(m, value, "notPersistent");
  }
  get(mutable) {
    return { mutable: mutable + this.id };
  }

 // use
create(){

  this.set("cover", "cover1");
  this.set("avatar", "avatar1");

  profile({
      cover: this.get("cover"),
      avatar: this.get("avatar"),      
    }).create("#app", { clear: true });

 }
}


```