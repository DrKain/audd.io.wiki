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
  
## [Example Response](https://github.com/DrKain/audd.io/wiki/Example-Responses#recognizewithoffset)  
