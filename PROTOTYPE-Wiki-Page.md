Heroku link:
https://wbdv-movie-rating.herokuapp.com/

Describe the API:
 
GET /movie/popular
        	Get popular movies result
 
The search criteria: NA(no need for input, fetch data of popular movies)
 
Example queries(Summary results):  
 
https://api.themoviedb.org/3/movie/popular?api_key=481adc0fe1fe4c92d90b3afd667e5e1c&language=en-US&page=1
 
List result of popular movie, when first landing the search page or search button is clicked with empty input.
 
Expected results(Details results):

![popular movies](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/popular%20movies.png)
(result shows popular movie result in our web page, this picture shows part of the result and may update result based on API’s data update)
![](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/popular-movies.png)
(part of the result in api example query, popular movies data)
 
Describe the API:
 
GET /search/{movie_title}
        	Get movies related to {movie_title}
 
The search criteria: movie title
 
Example queries(Summary results):  
        	https://api.themoviedb.org/3/search/movie?api_key=481adc0fe1fe4c92d90b3afd667e5e1c&query=batman
 
List the result of the movie with searching input (the example shows result of searching “batman” as movie title).
 
 
Expected results(Details results):

![](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/search%20batman.png)
(result shows searching result related to “batman” as movie title in our web page, this picture shows part of the result and may update result based on API’s data update)

![](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/search-batman.png)
(part of the result in api example query, movies result based on searching input “batman”)
 
Describe the API:
 
GET /movie/{movie_id}
 
Get movies related to {movie_id}
 
The search criteria: movie id
 
 
Example queries(Summary results):  
 
https://api.themoviedb.org/3/movie/732450?api_key=481adc0fe1fe4c92d90b3afd667e5e1c
 
List the detailed information of the batman movie (the example shows details of searching “732450” as movie id).
 
Expected results(Details results):
 ![](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/batman%20details.png)
(result shows movie - “Batman: Soul of the Dragon” details with movie id 732450)
 ![](https://github.com/Huilian-J/wbdv-sp21-movie-prototype-react/blob/master/images/prototype_images/batman-details.png)
(result shows movie - “Batman: Soul of the Dragon” details with movie id 732450)
           
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 


