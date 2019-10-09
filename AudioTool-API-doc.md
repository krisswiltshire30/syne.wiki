## _AudioTool is an object that contains functions which wrap the Web Audio API to provide easier setup and analysis of an audio stream from the browser._
### - Setup
The `setup()` method must be called before any other method is called: 
```javascript
AudioTool.setup()
```
This prompts the user for permission to use their microphone. Once the permission is granted, `AudioTool.isSetup` is set to true, which can be used as a condition for calling other methods:
```javascript
AudioTool.setup();
if (AudioTool.isSetup){
  levelArray = AudioTool.getLevels();
}
```
### - Array of Frequency values:
`AudioTool.getLevels()` => Uint8Array with 1024 values, each representing the current amplitude of a 20Hz slice of the spectrum. Values range from 0 to 255.


### - Sub, Bass, Mids and Treble

Four objects rely on AudioTool for providing data related to Sub bass, Bass, Mid and Treble frequencies by analyzing a slice of the array returned by `AudioTool.getLevels()`
 - **Sub**: First 3 values
 - **Bass**: 4th to 25th value
 - **Mids**: 26th to 204th value
 - **Treble**: All values from the 205th

Each of those have those methods available:
 - **_getEnergy() => Array_**

   Returns the corresponding slice of the `AudioTool.getLevels()` array, as described above.
 - **_getAvg(percent) => int or float_**

   Returns the average value of the getEnergy() array. If a truthy value is passed as the _percent_ argument, the method will return a value in the range 0 to 1 instead of the original 0 to 255.
 - **_getMaxLevel() => int_**

   Returns the maximum value of the getEnergy array.