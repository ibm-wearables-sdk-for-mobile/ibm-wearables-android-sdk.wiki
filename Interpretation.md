# Overview
Data interpretation is the process that turns raw data collected from the Wearable Devices into insights about the user's current situation, context, activity, mood, and more.

After you've successfully connected to the device and managed to get the necessary data,  typically, the next step would  be interpreting that data.
Data interpretation requires the utilization of an interpretation algorithm. 


Defining a custom interpretation algorithm
==========================================
You can define your own interpretation classes and register them using the `MobileEdgeController` class.

To create a new interpretation class, follow these steps:

1. Create a class that extends the `BaseInterpretation` class.
2. Initialize your class with a name relevant to the type of interpretation (for example "High Temperature Detection").
3. Register listeners for the sensors required by your interpretation.
4. Implement the logic of the interpretation.

**Example:** Identify when a user goes to sleep.

In this example, we will create a simple algorithm that identifies a situation of sleeping (for simplicity, let's say a user  is assumed to be sleeping when his heart rate dropps below 64 beats per minute).

In this example the the new interpretation will be represented by the `SleepDetection` class.


**Example:** Create the `SleepDetection` class.
```java 

//Step 1: create class that extends BaseInterpretation
public class SleepDetection extends BaseInterpretation {

    public SleepDetection() {
        //Step 2: initialize the class using a custom interpretation name
        super("Sleep Detection");
    }
    //this listener will be called every time the heart rate is changed
    SensorDataListener<HeartRateData> heartRateListener = new SensorDataListener<HeartRateData>() {
        @Override
        public void onSensorDataChanged(HeartRateData data) {
            detectSleepingLogic(data);
        }
    };

    //Step 3a: register the interpretation to use the heart rate sensor
    @Override
    public void registerForEvents(Sensors sensors) {
        sensors.heartRate.registerListener(heartRateListener);
    }

    //Step 3b: unregister the interpretation from using the heart rate sensor
    @Override
    public void unregisterEvents(Sensors sensors) {
        sensors.heartRate.unregisterListener(heartRateListener);
    }

    //Step 4: implement the logic of the interpretation
    private void detectSleepingLogic(HeartRateData data){

        //once the heart rate drops below 64 a notification will be send to the controller
        if (data.hearRate < 64){
            notifyResult("Sleeping heart rate was detected");
        }
    }
}
```

Once you have created your custom interpretation, you can register it in the system using the `MobileEdgeController`.

Registering an interpretation
==========================================


The registration of the interpretation class can be achieved using a single call to the `registerInterpretation` method of the `MobileEdgeController`.

To receive notification about the detection of the interpretation, you will need to register a listener for the interpretation. To register the listener use `setListener` method of your interpretation.

 **Example:** Register the custom `SleepDetection` interpretation class.
 
```java
//create a new instance of the 'SleepDetection' class
SleepDetection sleepDetection = new SleepDetection();

//register listener where you can react to the interpretation detection.
sleepDetection.setListener(new InterpretationListener() {
    @Override
    public void onInterpretationDetected(String name, Object additionalInfo) {
        //Will be called each time sleeping is detected.
        //You should implement your logic here (UI update, send data to server...)
    }
});

//register the interpretation in the system
controller.registerInterpretation(sleepDetection);
```
