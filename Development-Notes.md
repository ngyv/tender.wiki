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

### Match swipe 
([commit](https://github.com/ngyv/tender/commit/613c5b9ea732ecc8df9a38194605fa19e346a879))

![Match swipe](https://raw.github.com/ngyv/tender/master/screenshot/2%20-%20Match%20swipe.png "Match swipe")

### Navigation 
([commit](https://github.com/ngyv/tender/commit/6a5e1910193d92ad5103ef2cac638629f28f8022))

![Navigation](https://raw.github.com/ngyv/tender/master/screenshot/3%20-%20Navigation.png "Navigation")

### Saved profiles 
([commit](https://github.com/ngyv/tender/commit/446b37958f3bb1023d2908ea49bd9d595b9a038d))

![Saved profiles](https://raw.github.com/ngyv/tender/master/screenshot/4%20-%20Saved%20profiles.png "Saved profiles")

