# Overview
By default MobileEdge provides connecters to all Android Wear devices. However if you want to utilize a different type of Wearable Device, you may utilize the SDK to create your own connector.

# How to create a custom connector
Each new connector must extend the base `DeviceConnector` class.

To create a custom connector follow these steps:

1. Update the name of the new device using the `deviceName` property. 
   It is recommended to update the name of the device using the base constructor of the connector.

  **Example:** Update the device name in the custom connector.
  ```java

  public class CustomExampleConnector extends DeviceConnector{

    public CustomExampleConnector() {
        super("Your Device Name");
    }
  }
  ```

1. Override the `getSupportedSensors` method to return all the sensor types that the new device supports.

  **Example:** Return the list of supported devices.
  ```java
  @Override
  protected List<SensorType> getSupportedSensors() {

    ArrayList supportedSensors = new ArrayList();
    supportedSensors.add(SensorType.Accelerometer);
    supportedSensors.add(SensorType.Gyroscope);
    ...

    return supportedSensors;
  }
```

1. Override the `connect` function. This will allow you to connect to your device.

 **Note:** Each connection process should end with notifying about the connection status
 (by calling to `updateConnectionStatus` method).

 **Example:** Connect to a custom device.
 ```java
 @Override
 public void connect(Context context, ConnectionStatusListener connectionListener){
    super.connect(context,connectionListener);

    //make a connection to your device, 
    //Don't forget to call updateConnectionStatus(ConnectionStatus.Connected) to update about the connection status
 }
```

1. Override the `disconnect` function to disconnect from your device.

 **Example:** Disconnect from a custom device. 
 ```java
 @Override
 public void disconnect() {
    super.disconnect();
    //Disconnect from your device
    //Don't forget to call updateConnectionStatus(ConnectionStatus.Disconnected) to update about the connection status
 }
```

1.  Override the `registerForEvents` method to update the system with new data from the device's sensors and any  responses to the system's operations such as turning on/off a specific sensor.

 The function `registerForEvents` receives a parameter of the type `SystemEvents`. Using this parameter you can obtain  `SensorEvents` for a specific type of sensor. Each `SensorEvents` variable
 contains three registration points to communicate with the rest of the system:

  1. `turnOnCommand` - Registers the listener for turning the sensor on. 
  2. `turnOffCommand` - Registers the listener for turning the sensor off. 
  3. `dataEvent` - Updates the system with new data that was received from the device.

 **Example:** Register the accelerometer commands and data event.
 ```java
 @Override
 public void registerForEvents(SystemEvents systemEvents) {
 SensorEvents accelerometerSensorEvents = systemEvents.getSensorEvents(SensorType.Accelerometer);

 accelerometerSensorEvents.turnOnCommand.addHandler(new SensorDataListener<Void>() {
    @Override
    public void onSensorDataChanged(Void data) {
        //turn the accelerometer sensor on
    }
 });

 accelerometerSensorEvents.turnOffCommand.addHandler(new SensorDataListener<Void>() {
    @Override
    public void onSensorDataChanged(Void data) {
        //turn the accelerometer sensor off
    }
 });
 }
```

Usually you will want to save the `accelerometerSensorEvents` to trigger updates about newly received data from the accelerometer sensor of your device.

Let's suppose your implementation has a function  callback (for example `onAccelerometerDataChanged`) to update accelerometer data when your device data changes. This function should trigger updates about the newly received data using the `accelerometerSensorEvents.dataEvent.trigger` method.

 **Example:** Trigger updates about changes in the accelerometer sensor data.
```java
//this is private function in your custom implementation, make sure this function
//is called every time accelerometer data of your device changes 
func onAccelerometerDataChanged(Object rawData){

     //this instance will hold the accelerometer data in system format
     AccelerometerData accelerometerData = AccelerometerData()
        
     //convert your raw data to systems data units
     accelerometerData.x = //get the x value from your 'rawData' parameter
     accelerometerData.y = //get the y value from your 'rawData' parameter
     accelerometerData.z = //get the z value from your 'rawData' parameter
     
     //trigger event about the change in the accelerometer data
     accelerometerSensorEvents.dataEvent.trigger(accelerometerData)
}
```