There are some practices already tried by the WinnetouJs developer community and here we gather some good practices and shortcuts created by users of our framework.

# PDU - Principle of data updating

This principle shows us how to make our event listeners always work with the most up-to-date version of the data.
The summary is if a variable is updated within a function and passed later to our event listener, it must be initialized outside the function.

On this way, var2 will never change:
```javascript
let var1 = "Hello World";
  function ghostInTheShell() {
    Winnetou.select("#app").html("");

    let test22 = teste16({ text: var1 }, { identifier: "k" }).create(
      "#app"
    );

    let bot22 = teste16({ text: "clique aqui" }).create("#app");

    Winnetou.on("click", test22.ids.teste16, ev => {
      console.log("clique 1");
    });

    let var2 = var1;

    Winnetou.on("click", test22.ids.teste16, ev => {
      console.log(var2);
    });

    Winnetou.on("click", bot22.ids.teste16, ev => {
      var1 = "user2";
      ghostInTheShell();
    });
  }
```

Declare var2 outside of ghostInTheShell instead.

```javascript
let var1 = "Hello World", var2;
  function ghostInTheShell() {
    Winnetou.select("#app").html("");

    let test22 = teste16({ text: var1 }, { identifier: "k" }).create(
      "#app"
    );

    let bot22 = teste16({ text: "clique aqui" }).create("#app");

    Winnetou.on("click", test22.ids.teste16, ev => {
      console.log("clique 1");
    });

    var2 = var1;

    Winnetou.on("click", test22.ids.teste16, ev => {
      console.log(var2);
    });

    Winnetou.on("click", bot22.ids.teste16, ev => {
      var1 = "user2";
      ghostInTheShell();
    });
  }
```


# PSM - Principle of single mutation.

This pattern guides us to create two methods within our classes whenever we use the `new Class` constructor to create constructos.

```javascript

class Make{

  constructor() {
    this.id = Date.now();
  }

  // PSM Set
  set(mutable, value) {
    let m = mutable + this.id;
    Winnetou.setMutable(m, value, "notPersistent");
  }
  // PSM Get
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

# PLC - Principle of Loader Constructo

Most of the time we will use our constructos together with the fetch API to load information from an endpoint and fill the elements of the constructo with the information received. However, we need the constructo to be presented at the moment of user interaction, so that there is no feeling of delay. For this we use the PLC, which guides us in the best way to use the same constructo as its own loader. The secret is to use classes as non-mandatory elements and in scss to use a background loader or another background. Take a look.

`app.scss`
```css
.name {
    width: 100%;
    text-align: center;
    span {
      display: inline-block;
      min-width: 300px;
      height: 30px;
      font-size: 25px;
      color: $COLOR_fg;
      font-weight: bold;
    }
    .loader {
      background-color: $COLOR_loader;
    }
  }
```

`app.js`
```javascript
this.profile = profile({
      cover: Settings.getCoverLoader(),
      avatar: Settings.getCoverLoader(),
      class: "loader",
    }).create('#app');

this.loadData();

async loadData() {
    const returnedDataProfile = new _IModalProfile(
      await api.get(`/someData`)
    );

    this.set("cover", Settings.getCoverLoader());
    this.set("avatar", Settings.getCoverLoader());

    profile({
      cover: this.get("cover"),
      avatar: this.get("avatar"),
      name: returnedDataProfile.nome,
    }).create(this.modalProfile.modal.modal, { clear: true });

    getImage(Settings.getCover(returnedDataProfile.uid)).then(
      cover => {
        this.set("cover", cover);
      }
    );

    getImage(
      Settings.getAvatar(returnedDataProfile.uid, "", "medium")
    ).then(avatar => {
      this.set("avatar", avatar);
    });
  }

```

`constructos.html`
```html
<winnetou description="Profile Basis">
  <div id="[[profile]]" class="profile">
    <div
      id="[[profileCover]]"
      class="cover"
      style="background-image: url('{{cover}}')"
    ></div>
    <div class="avatar">
      <div
        class="avatar-img"
        style="background-image: url('{{avatar}}')"
      ></div>
    </div>

    <div class="name">
      <span class="{{class?}}">{{name?}}</span>
    </div>
  </div>
</winnetou>

```





