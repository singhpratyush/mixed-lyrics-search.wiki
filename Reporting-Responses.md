# Reporting User Response to the Server

To build proper search results, we need to know what a user searched for and what he wants. The apps you use can send following GET request to help in doing so - 

* `param`  
    Parameter user searched for.
* `ids_presented`  
    IDs that were presented to the user.
* `page`  
    The page on which the user clicked the result.
* `number`  
    Number of results presented.
* `id`  
    The ID of song user selected.

As a result, you will get a HTML5 code that will redirect you to the page of the song.