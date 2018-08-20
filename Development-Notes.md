# DIY time

Good news, there's already a cli for us to use when creating a new application. Just plug and play like below.

```
npm install -g ember-cli
ember new tender
cd tender
```
For library install details, see commits with `[LIB]` prefix. They're mostly ember addons so you can install using `ember install ember-addon-name`.

To generate routes, components, etc...
```
ember generate route route-name
```
(*) Important to note that the naming of components has to be hyphenated. So a name like `image` for components will throw you a message like

> _You specified "image", but in order to prevent clashes with current or future HTML element names, you must include a hyphen in the component name._


🚀 To speed up development, we're not going to focus so much on styling and just rely on bootstrap 4 (yay, flex!) for most of it. Just import all your styles in `app/styles/app.scss` and voila 💄 ✨ 

# Screenshots
### Initial layout 
([commit](https://github.com/ngyv/tender/commit/272abedc941de9b8b0d7d4700d9deecb13f15b02))

![Initial layout](https://raw.github.com/ngyv/tender/master/screenshot/1%20-%20Initial%20layout.png "Initial layout")

Here we have two main sections - `left-navigation` and `matches-content` (as you may or may not know, tinder has messages displayed on the right but since github removed private messaging functionality, we're not gonna worry about that for now).

The goal is to figure out how we should componentize the views without worrying about the routes.

### Match swipe 
([commit](https://github.com/ngyv/tender/commit/613c5b9ea732ecc8df9a38194605fa19e346a879))

![Match swipe](https://raw.github.com/ngyv/tender/master/screenshot/2%20-%20Match%20swipe.png "Match swipe")

Now, we worry about the routes. If you see the url, it's now `/recs` which is a new route that we've declared to show all the recommendations / profiles. What I did was I stubbed some results that I fetched from [github explorer](https://developer.github.com/v4/explorer/ "Dora should be on the page").

We also need an adapter for the route because this is straying away from the ember rest convention where the routes will request from `/${pluralize(routeName)}` and as I mentioned, naming affects everything so, route name will also be the model name and the generated controller (which you can choose to override), etc... you get the point. Oh, yes. We can just generate the adapter called `profile` since we're only applying to this one model. Alternatively, we can have a more generically named adapter with the custom urls and extend from that generic adapter for each model.

Anyway, ensure the `store` fetches from the right endpoint, we can override the `buildURL` method to return the url (`/db/profiles.json` in this case).

⚠️ it's `buildURL` not `buildUrl` like I so carelessly did the first time around 😅 

You can read more about the [RESTAdapter](https://emberjs.com/api/ember-data/release/classes/DS.RESTAdapter "RESTAdapter the best adapter") and the other kinds of adapters on Ember Data [here](https://emberjs.com/api/ember-data/release/modules/ember-data "Ember Data API").

I've also gone ahead to create the nested routes `/recs/profile` will show the detail of the current profile and `likes` (kinda redundant without the messaging but I'll copy pasta for now and figure it out later) along with `likes/profile`.

### Navigation 
([commit](https://github.com/ngyv/tender/commit/6a5e1910193d92ad5103ef2cac638629f28f8022))

![Navigation](https://raw.github.com/ngyv/tender/master/screenshot/3%20-%20Navigation.png "Navigation")

Ah, slightly better styling (I realized how alike it looked with another *cough*coffeemeetsbaged*cough* app). 

This is mostly styling but one thing I wanna mention is the ability to have `classNames` on components i.e. `/components/navigation-header.js` will allow us to attach the class to the container class. This along with `tagName` will give you something very close to having Fragments.

Another interesting thing I didn't use here is `classNameBindings` and `attributesBindings` which you can read more about on the [ guides 🔌 ](https://guides.emberjs.com/release/components/customizing-a-components-element/ "Customizing a component element in Ember").

### Saved profiles 
([commit](https://github.com/ngyv/tender/commit/446b37958f3bb1023d2908ea49bd9d595b9a038d))

![Saved profiles](https://raw.github.com/ngyv/tender/master/screenshot/4%20-%20Saved%20profiles.png "Saved profiles")

So, at this point you'd notice that the order of the saved contacts are dependant on the order of `profiles` loaded from the json file we stubbed. This is not really an expected behaviour and we should really fix that.

💁  If you look at `navigation-content.hbs`, we used a nifty template helper to iterate all the saved profiles `each`.

### Match instructions
([commit](https://github.com/ngyv/tender/commit/22c15595c8fef18cb76762e102ce5b0385d3eba7))

![Match instructions](https://raw.github.com/ngyv/tender/master/screenshot//5%20-%20Match%20instructions.png "Match instructions")

Here we made our first really reusable component `svg-icon` which wraps the `svg-jar` component provided by [this library](https://github.com/ivanvotti/ember-svg-jar#installation).

I generally use the `.js` to declare the expected properties and what it does. 

💁 If you take a look at the `svg-icon.hbs` file, we used a couple more template helpers like `concat`, `if`, `else`, and `yield`. This is just a taste of how powerful Ember is right out of the box. ⚡️ 

### Animate via css
([commit](https://github.com/ngyv/tender/commit/11c72916f04d1fbc91af7021b0073b0333d4df37))

![Animate swipes](https://raw.github.com/ngyv/tender/master/screenshot/6%20-%20Animate%20swipe.gif "Animate swipes")

The simple animation is brought to you by some css, `classNameBindings`, and Ember's run loop. The `later` function is very similar to `setTimeout` and it's even noted in the Ember docs
> You should use this method whenever you need to run some action after a period of time instead of using setTimeout(). This method will ensure that items that expire during the same script execution cycle all execute together, which is often more efficient than using a real setTimeout. - [source](https://www.emberjs.com/api/ember/3.2/functions/@ember%2Frunloop/later)

### Animate with icon blocks
([commit](https://github.com/ngyv/tender/commit/53e399b666f0fb7d2d450c15099c0ad76d8e531e))

![Animate with icon blocks](https://raw.github.com/ngyv/tender/master/screenshot/7%20-%20Animate%20with%20icon%20block.gif "Animate with icon blocks")


Other concepts that might've been missed:
- initializers
- RESTAdapters
- RESTSerializers
- tests