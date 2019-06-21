# Date Picker : flatpickr
### Links
[Docu : https://flatpickr.js.org/](https://flatpickr.js.org/)

[Examples: https://github.com/flatpickr/flatpickr](https://github.com/flatpickr/flatpickr)

### How to
1. On javascript/plugins, create file `flatpickr.js` :
```js
import flatpickr from "flatpickr";
import "flatpickr/dist/flatpickr.min.css"; // Note this is important!

flatpickr(".datepicker", {
  altInput: true,
  altFormat: "j F, Y",
  dateFormat: "Y-m-d",
});
```
2. import it on webpacker (javascript/packs/application.js) : 
```js
import "../plugins/flatpickr";
```
3. On the views file, on the field to add the date picker, add a class `datepicker` (or the same with an ID instead)
Example with simple_form :
```ruby
<%= f.input :due_date, as: :string,
             input_html: {class: "datepicker"},
             required: true %>
```

# Yearly calendar
### Links
[Official website](https://www.bootstrap-year-calendar.com/)

[Examples with associated code](https://www.bootstrap-year-calendar.com/#Examples/Full%20example)

[Main github repo](https://github.com/Paul-DS/bootstrap-year-calendar)


