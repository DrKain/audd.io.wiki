This method is used to detect using singing or humming as a source. The response may not be accurate.

## fromURL
Simply pass a URL as the first argument  

```typescript  
audd.recognizeWithOffset.fromURL('https://example.com/test.mp3').then((res) => {
    res.result.list.forEach((song) => {
        console.log(`${song.title} by ${song.artist}`);
    });
}); 
```

## fromFile
Pass the path to a file as the first argument. The promise will be rejected if the file does not exist to avoid wasting a request.  

```typescript  
audd.recognizeWithOffset.fromFile('path/to/test.mp3').then((res) => {
    res.result.list.forEach((song) => {
        console.log(`${song.title} by ${song.artist}`);
    });
}); 
```  
  
## Example Response  
  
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
