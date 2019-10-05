## Problem:
- Our app is browser based
- We want want our tests to run in the browser
- We also want TravisCI to run our tests in the browser.

***


## How we solved it : :sunglasses::sunglasses::sunglasses:
### Running tests within a browser context
We first considered Jest for our testing suite. But Jest runs in Node. It does provide a _virtual DOM_ for browser based apps but this virtual DOM doesn't make use of the Web Audio API which is at the core of Syne.

We then decided to move over to Jasmine stand-alone which uses an html file to load both source and test files in a browser.

But how can we tell Travis to open this html file and verify it's all green for the build to pass?
**KARMA is how!**

### What is Karma ?

Karma is a test runner, which means it uses our testing framework (jasmine) to run our tests. But it does that IN A BROWSER! We just have to tell it to take those source files, take those spec files, and load them in Firefox, Chrome, or whatever browser we want.

Now we can tell Travis to run Karma, and if all tests are green the build passes!

### TravisCI, GUI applications, and virtual displays.

One last hiccup though: a browser is a GUI program, meaning it needs a display to run on. A CI's environments are very basic systems (in our case a stripped down version of the Ubuntu OS), that are only able to run commands in the terminal. Tell it to open a GUI app, and the GUI app will crash because it can't find a display.
But TravisCI's environments also have a version of Firefox pre-installed. That's great, still can't run it.

The solution is to load a "virtual display" that Firefox will be able to find when it runs. The Karma documentation for that seems obsolete as it gives two commands to run at the "before scripts" stage:
```
before_script:
 - export DISPLAY=:99.0
 - sh -e /etc/init.d/xvfb start
```
First line is setting an environment variable for the display, second line runs the virtual display.

*But it doesn't work*.

Instead, that virtual display can be enabled by requiring a "service" from Travis:
```
services:
  - xvfb
```

Now we can run Karma within our build, which will launch Firefox loaded with our source files and jasmine spec files, which will use that display. :tada:
