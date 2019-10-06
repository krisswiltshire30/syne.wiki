# class AudioTool

The AudioTool class contains static (class) methods that wrap the Web Audio API and allow for audio stream analysis.

**NOTE** : The .getAudioInput() method needs to be called within an async function, due to the fact that all analysis relies on the user giving permission to access their audio stream.

Example usage:

```javascript
let context, source, analyser;

(async () => {
  context = new AudioContext || new webkitAudioContext;; //initializes an audio context
  source = await AudioTool.getUserInput(context); // returns an audio node
  analyser = AudioTool.getAnalyser(source, context); // uses the context to create an analyser node
                                                     // and connects it to our source
})();
```

***

## AudioTool::methods (class/static methods)

- static getLevels(_analyser_) => _Array_

- static getBassEnergy(_analyser_) => _Array_

_...To be completed_