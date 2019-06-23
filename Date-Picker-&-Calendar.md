# Date Picker : flatpickr
### Links
[Docu : https://flatpickr.js.org/](https://flatpickr.js.org/)

[Examples: https://github.com/flatpickr/flatpickr](https://github.com/flatpickr/flatpickr)

[Le Wagon tutorials - flatpickr](https://kitt.lewagon.com/knowledge/tutorials/flatpickr)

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

### How to
1. On javascript/plugins, create file `init_year_calendar.js` :
```js
import Calendar from 'js-year-calendar';
import 'js-year-calendar/dist/js-year-calendar.css';

const initYearCalendar = () => {

  // create the year calendar
  const calendar = new Calendar('#calendar', {
    style:'background', // this display the unavailability as full day color, otherwise it is just a line
    enableRangeSelection: true,
    minDate: new Date(), // to "grey" all the past days. todo : find a way to remove the old months from the DOM
    weekStart: 1
  })

  // grab the unav_ranges given through the html to display the unavailability range
  const unav_ranges = JSON.parse(document.querySelector('#calendar').dataset.unav_ranges);

  // we receive the unav_ranges "raw", we need to convert the dates to correct JS format, and to add the color and grab the id to be able to delete it
  const unav = []
  unav_ranges.forEach((unav_range) => {
    unav.push({ id: unav_range.id, startDate: new Date(unav_range.startDate), endDate: new Date(unav_range.endDate), color: "#b0367d" })
  });

  // set the calendar unavailabilities period on the calendar
  calendar.setDataSource(unav)

  // the action when a range (can be a single day) is clicked on the calendar
  document.querySelector('#calendar').addEventListener('selectRange', function(e) {

    if (typeof e.events[0] !== 'undefined'){ // mean we already have an event at one of this date

      // set the text on the modal
      document.querySelector('#delete-event-modal-content').innerText = `Delete the unavailability from the ${e.events[0].startDate.toLocaleDateString("de-DE")} to the ${e.events[0].endDate.toLocaleDateString("de-DE")} ?`

      // display the modal itself (the html is on the view/nurse_unavailabilities/index.html.erb)
      $('#delete-event-modal').modal();

      // the action when the button "save" of the modal is clicked
      $('#delete-event').off().click(function() { // .off() allow to remove the previous click on the memory, otherwise this fonction is called several time

        // this is the ajax call the controller to delete the unavailability
        Rails.ajax({
          url: `/nurse_unavailabilities/${e.events[0].id}`,
          type: "DELETE",
          // data: `id=${e.events[0].id}`,
          success: function(data) {
            console.log(data);
          }
        });
        $('#delete-event-modal').modal('hide'); // to close the modal
        location.reload(); // todo : improve that, it is very bad looking. At minimum the refresh should be call by the controller (but it doesn't work so far...)
      });

    }
    else { // no unavailability yet at this day or within the selected period

      // create the date picker for the start day on the modal (=pop-up)
      const startDateFlatpickr = $('#event-modal input[name="event-start-date"]').flatpickr({
        defaultDate: e.startDate,
        altInput: true,
        altFormat: "j F Y",
        dateFormat: "Y-m-d",
        minDate: "today",
        "locale": {
                "firstDayOfWeek": 1 // start week on Monday
            },
      });

      // create the date picker for the end day on the modal
      const endDateFlatpickr = $('#event-modal input[name="event-end-date"]').flatpickr({
        defaultDate: e.endDate,
        altInput: true,
        altFormat: "j F Y",
        dateFormat: "Y-m-d",
        minDate: "today",
        "locale": {
                "firstDayOfWeek": 1 // start week on Monday
            },
      });

      // display the modal itself (the html is on the view/nurse_unavailabilities/index.html.erb)
      $('#event-modal').modal();

      // the action when the button "save" of the modal is clicked
      $('#save-event').off().click(function() { // .off() allow to remove the previous click on the memory, otherwise this fonction is called several time
        // console.log("from : " + startDateFlatpickr.selectedDates[0] + " to : " + endDateFlatpickr.selectedDates[0])

        // this is the ajax call the controller to create the unavailability
        Rails.ajax({
          url: "/nurse_unavailabilities",
          type: "POST",
          data: `start=${startDateFlatpickr.selectedDates[0]}&end=${endDateFlatpickr.selectedDates[0]}`,
          success: function(data) {
            console.log(data);
          }
        });
        $('#event-modal').modal('hide'); // to close the modal
        location.reload(); // todo : improve that, it is very bad looking. At minimum the refresh should be call by the controller (but it doesn't work so far...)
      });
    } // end else (create an unavailability)

  }) // end of the action day or range clicked

};

export { initYearCalendar };
```
2. import it on webpacker (javascript/packs/application.js) : 
```js
import { initYearCalendar } from '../plugins/init_year_calendar';
initYearCalendar();
```
3. On the views file :
* add an empty div with 
  * id="calendar" 
  * sending in json the data to be displayed on the calendar
  ```html
  <div id="calendar" data-unav_ranges="<%= @unavailabilities.to_json %>"></div>
  ```
* create the modal for new unavailability
  ```html
   <!-- the modal for new unavailability -->
      <div class="modal fade" id="event-modal">
          <div class="modal-dialog">
              <div class="modal-content">
                  <div class="modal-header">
                      <h5 class="modal-title">Unavailability</h5>
              <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                <span aria-hidden="true">&times;</span>
              </button>
                  </div>
                  <div class="modal-body">
                      <input type="hidden" name="event-index">
                      <form class="form-horizontal">

                        <div class="form-group row">
                            <label for="min-date" class="col-sm-4 control-label">Dates</label>
                            <div class="col-sm-8">
                                <div class="input-group input-daterange" data-provide="datepicker">
                                    <input id="min-date" name="event-start-date" type="text" class="form-control">
                                      <div class="input-group-prepend input-group-append">
                                          <div class="input-group-text">to</div>
                                      </div>
                                    <input name="event-end-date" type="text" class="form-control">
                                </div>
                            </div>
                        </div>
                      </form>
                  </div>
                  <div class="modal-footer">
                      <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
                      <button type="button" class="btn btn-primary" id="save-event">
                          Create the unavailability
                      </button>
                  </div>
              </div>
          </div>
      </div>
  ```
* create the modal for delete
   ```html
   <!-- the modal to delete an existing unavailability -->
      <div class="modal fade" id="delete-event-modal">
          <div class="modal-dialog">
              <div class="modal-content">
                  <div class="modal-header">
                      <h5 class="modal-title">Delete an unavailability (you are available !)</h5>
              <button type="button" class="close" data-dismiss="modal" aria-label="Close">
                <span aria-hidden="true">&times;</span>
              </button>
                  </div>
                  <div class="modal-body" id="delete-event-modal-content">

                  </div>
                  <div class="modal-footer">
                      <button type="button" class="btn btn-default" data-dismiss="modal">Cancel</button>
                      <button type="button" class="btn btn-primary" id="delete-event">
                          Delete the unavailability
                      </button>
                  </div>
              </div>
          </div>
      </div>
   ```
4. On the controller
* index must send the unavailabilities data to the view
   ```ruby
     def index
    @nurse = current_nurse

    # to display the unavailabilities on the yearly calendar
    @unavailabilities = @nurse.unavailabilities.map do |nurse_unav|
      {
        startDate: nurse_unav.start_date,
        endDate: nurse_unav.end_date,
        id: nurse_unav.id,
      }
    end
  end
  ```
* create and destroy will find theirs datas on the `params` as usual