### Install:  
When using the free/trial plan, you will be limited to 200 requests before your API Key stops working.  

```
npm install audd.io  
```
  
#### Usage:  
Create a new instance of the **Audd** class.  
  
```typescript
import { Audd } from 'audd.io';

const audd = new Audd('api_key');
```   
  
### audd.fromURL  
Attempts to guess a song using the first 18 seconds of audio. If unable to match the song `result` will be `null`
```typescript  
audd.fromURL('https://audd.tech/example1.mp3').then(res => {
    if(res.result) {
        console.log(res.result.title + ' by ' + res.result.artist);
    }
}) 
```

### audd.fromFile  
Works exactly the same as the previous method, but the input is a file. The promise will be rejected if the file does not exist.  
```typescript  
audd.fromFile('path/to/file'); 
```  
  
### audd.guessFromFile
This is the method for recognition by humming/singing. We can't guarantee any accuracy for this method.
```typescript
audd.guessFromFile('path/to/file').then((res) => {
    res.result.list.forEach((item) => {
        console.log(`${item.title} by ${item.artist} (score: ${item.score})`);
    });
});
```  
  
### audd.guessFromURL
Works exactly the same as the previous method, but the input is a file. The promise will be rejected if the file does not exist.  
```typescript  
audd.guessFromURL('path/to/file'); 
``` 
