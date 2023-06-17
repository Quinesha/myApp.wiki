## What is an API?
An API is a collection of data collected and stored on an external source or web based database that can be used as a source to gather data without actually adding that data into your code. You do need to add this API however and usually need an API key to actually access it. 

## What API's did I find? 
For my project I wanted to use an API that had data about the type of shows I wanted to showcase in myApp. Which in this case was cartoons. But when I started researching API's I found that there isn't currently an API that lists just cartoon shows or animated shows. I found API's dedicated to specific animated shows however. API's such as:

* The Adventure Time API
* The Rick and Morty API
* The PokéAPI
* South Park API etc.

This however didn't exactly meet my needs. I needed an API with more extensive information about a larger number of different cartoons. So I thought Maybe Netflix had an API, they did not (at least not a public one). So then I thought, maybe there's some kind of database API for all kids of shows. Because there should theoretically be cartoons in there. As a result I found the following 2 API's:

* The OMDb API (Open Movie Database API) and
* TMDb API (The Movie Database API)

The movie database API ended up being easier to implement because it is completely free to use unlike the OMDb api which ahs some kind of tier system.
Which is Why my current web API is: The Movie Database API (from which I exclusively use animated entertainment data).

## How does TMDB API work?
For this API you need an Authentication key that is paired with your personal IMDB account. in your account you can request this key. And you can apply it as follows:
```
const apiKey = "your-API-key"
const baseUrl = "https://api.themoviedb.org/3/tv/"
```
After this you can fetch specific data from the API and display it on your webpage. In my case I specifically fetch the showID, title and overview. So the user can easily find the show but also get a bit of information about it to see if it would be something that they might enjoy.

## Deliberately chosen web API
For my extra web API (by which I mean a web API that I didn't use out of necessity. Like fetch) I specifically chose the [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) because during the development of myApp I ran into the annoyance of having to re-enter all the information in the signup form in case of an error. Because of this I could imagine a potential user running into this problem as well. A user might easily get discouraged from signing up when they are faced with a minor inconvenience. That's why I decided on this API. 

This API works by temporarily storing data from the user in their device's local storage. I applied it to my code in such a way that when an error occurs the data is stored, and can be retrieved and used after the error has loaded. It is also updated if the user fills in something else and they have another error. It remembers the last thing added into the input field. This saves the user from having to fill the form out all over again.

## Sources
* https://www.omdbapi.com/
* https://developer.themoviedb.org/reference/intro/getting-started
* https://chat.openai.com/