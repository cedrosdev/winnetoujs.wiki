The route system is already embedded in WinnetouJs and is responsible for creating dynamic routes on the frontend and making accessible the return of the physical button of the smartphones and returns of the browsers.

To use the first thing to do is define the routes in the createRoutes method.

## createRoutes

Routes receive functions that are called when the route is accessed by Winnetou.navigate().
Be careful in use this functional paradigm because that functions needs to be global, so you need to add then to window. Just in development mode, after compile with webpack it is not need anymore.

```javascript
// using functional paradigm
window.render = render;
// or
window.myProfile = function(){
  // do stuff
}

Winnetou.createRoutes(
  {
    "/": render,
    "/profile": myProfile,
    "/profile/:user": user => profile(user),
    "/profile/:user/:session": (user, session) =>
      profileSession(user, session),
    "/404": notFound,
    "/:session": session => page(session),
    menu,
    preferences,
  },
  {
    onBack: () => {
      console.log(
        "This will be triggered when user press back button"
      );
    },
    onGo: () => {
      console.log(
        "This will be triggered when user go to a route"
      );
    },
  }
);
```

## Using with OOP

If you are using the OOP (Object-oriented programming) paradigm, you will need to use arrow functions in createRoutes method. Don't forget to call method by ```()```, otherwise it throws an error.

```javascript
Winnetou.createRoutes(
  {
    "/": () => {
    this.render()
    },
    "/profiles/:user": user => this.profile(user),
    // pass method
    "menu": () => this.menu() 
  }
)
```

## Winnetou.navigate()

It is responsible for accessing the route function and changing the browser URL.

```javascript

Winnetou.navigate("/profile/John");

```

## Winnetou.pass()

Sometimes we want to set up a screen or a menu but we don't want to change the url, but we want to be able to return with the click of the physical button, for that we have to use the pass();

The pass method also accepts parameters like navigate.

The difference between pass and navigate is that navigate starts with a ```/``` and pass don't.


```javascript

Winnetou.createRoutes(
  {
    "/": () => {
    this.render()
    },
    "/profiles/:user": user => this.profile(user),
    menu: () => this.menu(),
    "userMenu/:user" : user => this.userMenu(user)
  }
)

Winnetou.pass("menu");

Winnetou.pass(`userMenu/${login}`);

```

## Using URL parameters

Winnetou router supports multiple route parameters in the url, just configure them correctly in the create routes and pass the parameters to the function.

```javascript
// configure the route and pass the parameters to the function
 "/profile/:user/:session": (user, session) =>
      profileSession(user, session)

// call winnetou navigate properly
Winnetou.navigate("/profile/John/friends")


```

























