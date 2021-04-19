

## fromURL
Simply pass a URL as the first argument  

```typescript  
audd.recognize.fromURL('https://example.com/test.mp3').then((res) => {
    // res.result is null if no match found
    if (res.result) console.log(`${res.result.title} by ${res.result.artist}`);
});  
```

## fromFile
Pass the path to a file as the first argument. The promise will be rejected if the file does not exist to avoid wasting a request.  

```typescript  
audd.recognize.fromFile('path/to/test.mp3').then((res) => {
    // res.result is null if no match found
    if (res.result) console.log(`${res.result.title} by ${res.result.artist}`);
});  
```  
  
## Example Response  
  
```json
{
  "status": "success",
  "result": {
    "artist": "Imagine Dragons",
    "title": "Warriors",
    "album": "Warriors",
    "release_date": "2014-09-18",
    "label": "Universal Music",
    "timecode": "00:40",
    "song_link": "https://lis.tn/Warriors"
  }
}
```
