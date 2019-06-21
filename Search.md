Content on this page :
* [Link](Search#link)
* [Search in text](Search#search-in-text)
  * [Complex using GEMs](Search#complexe-search-using-specifics-gem)
  * [Basic](Search#basic-search)
    * [Full correspondance (1 word)](Search#full-correspondance-search-of-1-word)
    * [Partial & case insensitive (1 word)](Search#partial-and-case-insensitive-match-search-of-1-word)
    * [Multiple column and table (1 word)](Search#multiple-columns-and-table-search-or-search-of-1-word)
    * [Multiple table (several words)](Search#multiple-words-search-on-multiple-tables)
* [By location](Search#by-location)
* [By date or period of time](Search#by-date-or-period-of-time)
* [Use model `scope`](Search#use-model-scope)
* [Mix Several Search Criterias (&, |, -)](Search#mix-several-search-criterias)

***

# Link 
[Search lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F09-Airbnb-SMTP#source)

# Search in text
## Complexe search using specifics gem
see the lecture !
## Basic search
### Full correspondance (search of 1 word)
>  the `params[:query]` must be exactly the same than `title` to be selected
```ruby
@movies = Movie.where(title: params[:query])
```
### Partial and case Insensitive match (search of 1 word)
> ILIKE
```ruby
@movies = Movie.where("title ILIKE ?", "%#{params[:query]}%")
```
> will return movie "Superman" for a search `super`

> I on the ILIKE is for case Insensitive
### Multiple columns and table search (OR) (search of 1 word)
```ruby
sql_query = " \
        movies.title ILIKE :query \
        OR movies.syllabus ILIKE :query \
        OR directors.first_name ILIKE :query \
        OR directors.last_name ILIKE :query \
      "
@movies = Movie.joins(:director).where(sql_query, query: "%#{params[:query]}%")
```
### Multiple words search on multiple tables
> @@ is specific to postgreSQL for full text search
```ruby
 sql_query = " \
        movies.title @@ :query \
        OR movies.syllabus @@ :query \
        OR directors.first_name @@ :query \
        OR directors.last_name @@ :query \
      "
@movies = Movie.joins(:director).where(sql_query, query: "%#{params[:query]}%")
```
> but @@ is only for full name, "super" will not return "superman"

# By location
See also search by geocoder [search-using-geocoder](Geocoding-&-Mapbox-maps#search-using-geocoder)

## Example on monaleasing : 
```ruby
  def search_by_location(location, radius)
    radius = 5 if radius == ""

    profiles_by_location = policy_scope(Profile).near("%#{location}%", radius)

    artworks_filter = []
    profiles_by_location.each do |profile|
      profile.user.artworks.each { |e| artworks_filter << e }
    end

    return artworks_filter
end
```

## Example on mymidwive (user address is included into nurse working area) :
  ```ruby
    @near_nurses = []
    @nurses.each do |nurse|
      nurse_districts = nurse.districts
      nurse_districts.each do |district|
        district_radius = district.radius / 1000.00
        distance = @user.distance_to([district.latitude, district.longitude])
        if distance < district_radius
          @near_nurses.push(nurse) unless @near_nurses.include?(nurse)
        end
      end
    end
  ```

# By date or period of time
## example mymidwive
   ```ruby
    @ava_nurses = []
    Unavailability.all.each do |unav|
      period = (unav.start_date .. unav.end_date)
      unless period.include?(@date) # || unav.nurse.requests.user == current_user
        @ava_nurses.push(unav.nurse)
      end
    end
   ```
# Use model `scope`
> to create a collection according to one field value

On the model :
  ```ruby 
  scope :pendings, -> { where(status: 'pending') }
  scope :rejects, -> { where(status: 'rejected') }
  scope :accepts, -> { where(status: 'accepted') }
  scope :by_user, ->(a_user) { where(user: a_user) }
  ```
And to use them : 
  ```ruby
  def index
    @pending_requests = current_user.requests.pendings
    @accepted_requests = current_user.requests.accepts
    @rejected_requests = current_user.requests.rejects
  end
  ```
# Mix several search criterias
> When we have several arrays with results :
* [2, 3, 4] & [3, 4, 5] => [3, 4] (Intersection)
* [2, 3, 4] | [3, 4, 5] => [2, 3, 4, 5] (Union)
* [2, 3, 4] - [3, 4, 5] => [2, 5] (Difference)

## example mymidwife
> we wanted all nurses that are available AND working on the area AND matching languages and specialties, BUT not the one already requested
   ```ruby
   @match_nurses1 = @ava_nurses & @near_nurses & @languages_nurses & @specialties_nurses
   @match_nurses = @match_nurses1.reject do |nurse|
      nurse.requested_by_user?(current_user)
    end
   ```
to use the `requested_by_user? method, on the Nurse model : 
  ```ruby
  def requested_by_user?(a_user)
    requests.by_user(a_user).any?
  end
  ```
and on the model, define a scope : 
  ```ruby 
  scope :by_user, ->(a_user) { where(user: a_user) }
  ```