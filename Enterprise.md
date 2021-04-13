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
