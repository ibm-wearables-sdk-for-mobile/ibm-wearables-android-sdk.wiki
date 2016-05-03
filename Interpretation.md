# Overview
Data interpretation is the process that turns raw data collected from the Wearable Devices into insights about the user's current situation, context, activity, mood and more.

After you've successfully connected to the device and managed to get the necessary data, the next step would usually be interpreting that data.
Data Interpretation requires the utilization of an interpretation algorithm. 


Defining a custom interpretation algorithm
==========================================
You can define your own interpretation classes and register them using the `MobileEdgeController` class.

To create a new interpretation class, follow these steps:

1. Create a class that extends the `BaseInterpretation` class.
2. Initialize your class with a name relevant to the type of interpretation (for example "High Temperature Detection").
3. Register listeners for the sensors required by your interpretation.
4. Implement the logic of the interpretation.

## Example: Identifying when user goes to sleep ##

In this example, we will create a simple algorithm that identifies a situation of sleeping (for simplicity, let's say user considered sleeping when his heart rate dropped below 64 beats per minute).

In this example the the new interpretation will be represented by the `SleepDetection` class.


**Example:** Create the `SleepDetection` class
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

Once you have created your custom interpretation, you can register in the system using the `controller`.

Registering interpretation
==========================================

 **Example:** Using the custom `HighTemperatureDetection` interpretation class
 
```swift
//create a new instance of the 'HighTemperatureDetection' class 
//and register it with the listener function 'highTemperatureDetected'   
controller.registerInterpretation(HighTemperatureDetection(), withListener: highTemperatureDetected)
  
//this function will be called once the temperature of the device exceeds 80°F
func highTemperatureDetected(additonalInfo: AnyObject!) {
     print("The temperature of the device exceeds 80°F")
}
```
