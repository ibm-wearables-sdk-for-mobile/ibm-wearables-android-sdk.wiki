The recording application provides you with a url to download a `.js` gesture recognition algorithm file. Download the file and follow the following steps to integrate it into your application.


* Copy the `.js` file into your project.

  It is recommended to copy the `.js` to the assets folder of your project.


* Create an instance of the `Classification` class, and set a listener to get notifications when a specific gesture is detected


**Example:** Create `Classification` class instance and set its listener
```java

Classification classification = Classification(ApplicationContext)

//set the listener
classification.setListener(new InterpretationListener() {
        @Override
        public void onInterpretationDetected(String name, Object additionalInfo) {
            //Called once some gesture was detected

            if (name.equals("Hand Up")){
              //...
            }
        }
    });
```
* Register the classification using the controller.

**Example:** Register new instance of `Classification` class 
```java

//use the controller to register the classification
controller.registerInterpretation(classification)
```

* Load your `.js` gesture recognition algorithm files to the classification algorithm:

  Use `loadGesture` method to load all the gesture recognition algorithm files you want to detect in your app.

**Example:** Load the gesture algorithm files 
```java

//if for example you have two gestures HandUp.js and HandDown.js 
//then you should load both the gestures data into the classification

classification.loadGesture(ApplicationContext,"HandUp.js");
classification.loadGesture(ApplicationContext,"HandDown.js");
```
 