# Link 
[Search lecture](https://kitt.lewagon.com/knowledge/lectures/05-Rails%2F09-Airbnb-SMTP#source)

# Search in text
### Full correspondance (search of 1 word)
>  the `params[:query]` must be exactely the same than `title` to be selected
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