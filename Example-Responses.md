Below is a list of JSON responses showing what sort of information to expect from each method.  
Your IDE should work with the interfaces to allow code completion, but this is here in case it's not supported.  

## Free/Trial  
This is the sort of response you should expect from a successful response using the `fromFile` or `fromURL` methods on the `Audd` class.
```json
{
    "status": "success",
    "result": {
        "underground": "humming",
        "humming": true,
        "count": 5,
        "list": [
            {
                "score": 79,
                "artist": "Taylor Swift",
                "title": "Last Christmas"
            },
            {
                "score": 73,
                "artist": "WHAM!",
                "title": "LAST CHRISTMAS(PUDDING MIX)"
            },
            {
                "score": 65,
                "artist": "TAYLOR SWIFT",
                "title": "LAST CHRISTMAS"
            },
            {
                "score": 56,
                "artist": "Rob Thomas",
                "title": "Someday"
            },
            {
                "score": 56,
                "artist": "TANYA MARKOVA",
                "title": "DISNEY"
            }
        ]
    }
}
```  
## Free/Trial Guess  
This is the sort of response you should expect from a successful response using the `guessFromFile` or `guessFromURL` methods on the `Audd` class.
```json  
{
    "status": "success",
    "result": {
        "underground": "humming",
        "humming": true,
        "count": 5,
        "list": [
            {
                "score": 79,
                "artist": "Taylor Swift",
                "title": "Last Christmas"
            },
            {
                "score": 73,
                "artist": "WHAM!",
                "title": "LAST CHRISTMAS(PUDDING MIX)"
            },
            {
                "score": 65,
                "artist": "TAYLOR SWIFT",
                "title": "LAST CHRISTMAS"
            },
            {
                "score": 56,
                "artist": "Rob Thomas",
                "title": "Someday"
            },
            {
                "score": 56,
                "artist": "TANYA MARKOVA",
                "title": "DISNEY"
            }
        ]
    }
}
```  

  
## Enterprise  
This is the sort of response you should expect from a successful response using the `fromFile` or `fromURL` methods on the `AuddEnterprise` class.
```json  
{
    "status": "success",
    "result": [
        {
            "songs": [
                {
                    "artist": "Imagine Dragons",
                    "title": "Warriors",
                    "album": "Warriors",
                    "release_date": "2014-09-18",
                    "label": "Universal Music",
                    "timecode": "00:40",
                    "song_link": "https://lis.tn/Warriors"
                },
                {
                    "artist": "Alan Walker",
                    "title": "Faded",
                    "album": "Faded",
                    "release_date": "2016-02-12",
                    "timecode": "02:59",
                    "song_link": "https://youtu.be/60ItHLz5WEA"
                }
            ],
            "offset": "00:00"
        }
    ],
    "execution_time": "451.276339ms"
}
```