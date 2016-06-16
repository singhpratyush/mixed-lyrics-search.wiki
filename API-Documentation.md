# API Documentation

To get results for a search query, make a **GET** request at `/api` with parameters as mentioned below - 

* `search_param`  
    The search parameter. Supports [term prefixes](../Term-Prefixes).
* `page`  
    Page number of the result.
* `number`  
    Number of search results to be fetched.


The requests gets its response as JSON in following format (terms have usual meaning) - 
```json
{
    "status": "Error status - 0 (no error) or 1",
    "error_message": "If any",
    "search_parameter": "Parameter that user searched for",
    "page": "Page number of results",
    "number": "Number of results",
    "search_results": [
        {
            "id": "Song ID",
            "song": "Song Title",
            "song_url": "Location of song in website",
            "movie": "Movie/Album name",
            "movie_url": "Location of Movie/Album in website",
            "start_url": "Base URL of the website",
            "lyrics": "Lyrics of the song",
            "singers": "Singer(s) in Python list to string format",
            "director": "Director(s) in Python list to string format",
            "lyricist": "Lyricist(s) in Python list to string format"
        }
    ]
}
```