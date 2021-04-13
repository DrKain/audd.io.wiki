## Warning:  
This will use 1 request per 18 seconds of audio.
When you upload a file, The AudD servers think of it as a bunch of 18 seconds long audio chunks. If you don't want every one of these chunks to be recognized and counted as the requests, there are two parameters that you can use: skip and every.  
      
- `skip` - how many 18 seconds long audio chunks are skipped after the ones that are recognized.
- `every` - how many chunks should be recognized in a row.

So if you want to recognize 18 seconds, then skip 54 seconds, then recognize 18 seconds again, skip 54 seconds again, etc., these parameters should be skip=3 and every=1. If you want to skip 108 seconds instead so it counts as 1 request per 126 seconds of audio, send skip=6 and every=1.
  
This means if you upload a 2 minute audio file without using `skip` or `every`, you will use 7 of your requests.  

### Install:  
Install the same way you normally would  

```
npm install audd.io  
```
  
#### Usage:  
Create a new instance of the **AuddEnterprise** class.  
  
```typescript
import { AuddEnterprise } from 'audd.io';

const audd = new AuddEnterprise ('api_key');
```   
  
### audd.fromURL  
This will result in 1 result per 18 seconds of audio. Each result will contain an array of songs.  

[Example Response](https://github.com/DrKain/audd.io/wiki/Example-Responses#enterprise)  
```typescript  
audd.fromURL('https://audd.tech/djatwork_example.mp3').then((res) => {
    if (!res.result.length) return console.log('No results');

    const songs = res.result[0].songs;

    songs.forEach((song) => {
        console.log(`${song.title} by ${song.artist}`);
    });
});  
```

### audd.fromFile  
Works exactly the same as the previous method, but the input is a file. The promise will be rejected if the file does not exist.   
[Example Response](https://github.com/DrKain/audd.io/wiki/Example-Responses#enterprise)  
```typescript  
audd.fromFile('path/to/file'); 
```
