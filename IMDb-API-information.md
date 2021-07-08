## IMDb API information
***

rapidapi.com has a link talking about how to implement their imdb API here: [How to use the IMDb API](https://rapidapi.com/blog/how-to-use-imdb-api/)
* Requires creating an account (but their is a free tier - limit of 1000 requests/day)
* Once you create an account, an API Key is provided
* For Node.js, may require an npm install of a 3rd party request library, Unirest. However there does appear to be a HTTP native option as well (see [here](https://docs.rapidapi.com/docs/nodejs-1))

What may be of more interest is rapidapi's API for [Entertainment Data Hub](https://rapidapi.com/IVALLC/api/entertainment-data-hub/):
"_The API provides a powerful search of movies, games and TV series using multiple filters **including availability on streaming services**, year of release, ratings and more. Metadata and a poster for each game or movie title is returned as well as deep information about TV series and their seasons and episodes. There is also a Data Match Endpoint to input your own title details and match them to IVA’s professionally curated data set as well as an ID Match Endpoint to get IVA data based on 3rd party IDs such as IMDb, TMDb, etc._"