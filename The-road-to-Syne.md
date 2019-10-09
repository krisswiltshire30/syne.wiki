## Our process
We started the project by mobbing on the board. We decided early on that we wanted to create a real time audio visualiser with performers in mind. The MVP would be a program that takes an audio input stream and allows the user to place objects on a canvas that would react to certain frequencies, ie, bass, mid and low reactive objects like a square for bass, circle for mids, triangle for highs. The shapes would react by pulsing the scale of the object and returning to a base value. like the animation of a heart beating. 

We started experimenting with javascript and css. But it quickly become apparent that this was not the best approach. This was due to the fact that it would create a new style sheet each time. 

We also experimented with the P5 javascript library. This is a very powerful library which is very impressive, but it made the process almost to easy. What we tried to do in many lines of code was now shortened to approx 5 lines. However, we found that the performance of this library was not the greatest. P5 animations work with canvas, but to create a 2D animation, it draws a new object in the canvas and leaves the last artifact behind the canvas. Making the canvas clear allowed us to see what was going on behind the scenes. *post pic here*

Due to the performance issues and, as one of our core goals for this project was to learn, we decided to scrap the use of P5 and attempt to create the MVP without the use of P5. 

After more research into Web audio, we came across the Web audio api. This is a powerful plug in that allows a developer to take an audio signal and turn it into raw data. 

As we had decided early on that our basic need is to turn bass mid and high frequencies into useable numbers to change a shape. This was a perfect solution. However, this came with a steep learning curve.

Research into web animations brought us to 'WebGL'. This is a powerful javascript plug in that allows a browser to pass animation dependancies from the browser to the local graphics card. This means that the load is more evenly spread and gives the user the ability to process 3D images from within the browser. *Insert picture here*

We managed to get the correct data that we wanted by filtering the output into 3 bands (Bass, Mid, Treble) and then converting the output from the web audio api to an 8 bit array, filter the results down into numbers between 1.0 to 2.0. This meant that we could directly manipulate the scale of 3D objects.

After we got the data we wanted we had to go ahead and find ways to animate our scene and the child objects using the output. 

-TODO-