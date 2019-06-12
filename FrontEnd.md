# Files structures
```
.
└── app
    ├── assets
    │   └── images
    │   └── stylesheets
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
# scss
## SCSS variables
> You can now define graphic variables 🚀
```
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
```
.banner {
  background: red;
  h1 {
    font-size: 50px;
  }
}
## SCSS chaining
```
a {
  color: grey;
  &:hover {
    color: black;
  }
}
```
```