# Link
[Front end lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F04-Rails-mister-cocktail#source)

[My Front End Cheat Sheet](https://agp42.github.io/LeWagonCS/frontend.html)

[Le Wagon CheatSheets Javascript](https://kitt.lewagon.com/knowledge/cheatsheets/javascript)

[Le Wagon CheatSheets Flexbox](https://kitt.lewagon.com/knowledge/cheatsheets/flexbox)

[CSS tricks - FlexBox guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
# Files structures
```
.
└── app
    ├── assets
    │   └── images
    │   └── stylesheets
            ├── components
            │   ├── _index.scss               # Main components stylesheet
            │   ├── _alert.scss
            │   └── _navbar.scss
            ├── config
            │   ├── _bootstrap_variables.scss # Bootstrap variables override
            │   ├── _colors.scss              # Colors variables 🎨
            │   └── _fonts.scss               # Fonts variables ✍️
            ├── pages
            │   ├── _index.scss               # Main pages stylesheet
            │   └── _home.scss
            └── application.scss              # Main stylesheet - Open it!
    ├── controllers
    │   └── application_controller.rb
    ├── javascript
    ├── models
    └── views
        ├── layouts
        │   └── application.html.erb
        ├── pages
        │   ├── about.html.erb
        │   ├── contact.html.erb
        │   └── home.html.erb
        └── restaurants
            └── index.html.erb
```
![Layout/views](https://raw.githubusercontent.com/AgP42/LeWagonCS/master/img/layout_view.png)
# Bootstrap
> Create the project with Le Wagon minital template, or do it manually, check the page [Start-new-Rails-project](Start-new-Rails-project)

To enable Bootstrap responsiveness:
```html
<!-- app/views/layouts/application.html.erb -->

<!DOCTYPE html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">

  <!-- [...] -->
```
# Add image to asset with CURL
* `curl https://raw.githubusercontent.com/lewagon/fullstack-images/master/lewagon_logo.png > \
  app/assets/images/logo.png`
# scss
## SCSS variables
> You can now define graphic variables 🚀
```css
// Defining a variable
$gray: #F4F4F4;
$spacer: 8px;

body {
  background: $gray; // Using this variable
}

.btn {
  padding: $spacer ($spacer * 3);
}
```
## SCSS nesting
> don't do more than 1 level
```css
.banner {
  background: red;
  h1 {
    font-size: 50px;
  }
}
```
## SCSS chaining
```css
a {
  color: grey;
  &:hover {
    color: black;
  }
}
```
## images in scss
```css
/* app/assets/stylesheets/_logo.scss */

.logo {
  background-image: asset-url('logo.png');
  background-size: cover;
  height: 100px;
  width: 250px;
}
```