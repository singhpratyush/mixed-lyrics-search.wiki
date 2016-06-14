# Term Prefixes

Term prefixes are used to identify different fields and search them in Xapian. The term prefixes used in this project are - 
* `id`  
    For ID of the song.
* `song_name`  
    For title of song.
* `movie`  
    For album/movie name.
* `lyrics'  
    For lyrics.
* `singers`  
    For singers' name.
* `directors`  
    For directors' name.
* `lyricists`  
    For lyricists' name.

#### Usage

Suppose you wish to search for songs by `Eminem` in `Man Vs Machine` containing `try to bring my crew back`, just search for
```
singers:"eminem" movie:"man vs machine" lyrics:"try to bring my crew back"
```
in any case.  
Or if you just want to search for anything but have some information you may search like
```
shreya ghosal heropanti singers:"Arijit"
```
and you may end up getting `Aa Raat Bhar` on the top.