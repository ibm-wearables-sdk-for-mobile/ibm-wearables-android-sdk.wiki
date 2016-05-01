

Connecting to a device
------------------------


To connect to a Wearable Device, simply create an instance of the device's class and call the `connect` method of the controller.

**Example:** Start the connection process to Android Wear device
```java
controller.connect(Context, new AndroidWear())
```

You can receive updates about connection status to any class that implements `ConnectionStatusListener`.


**Example:** Connecting to a device and handling the connection status	 
  


```java
public class MainActivity extends Activity implements ConnectionStatusListener{

    MobileEdgeController controller = new MobileEdgeController();
    AndroidWear androidWear = new AndroidWear();


    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        controller.setConnectionListener(this);

        //connect to android wear device
        controller.connect(this,androidWear);
    }

    @Override
    public void onConnectionStatusChanged(String deviceName, ConnectionStatus status) {

        switch (status){

            case Connected:
                //Successfully connected to a device
                break;
            case Disconnected:
                //Disconnected from the device
                break;
            case BluetoothUnavailable:
                //Bluetooth of the mobile device is unavailable
                break;
            case DeviceUnavailable:
                //The device is unavailable
                break;
        }
    }
}
```
	
	
Reading the sensor data
------------------------


`MobileEdgeController` allows you to read specific sensor data independent of the device type.

To start receiving the sensor data you should follow the following steps:

1. Connect to a device.
2. Register a listener to a specific sensor.
3. Turn the specific sensor on.

Sensor types are chosen through the `sensors` variable of the <tt>MobileEdgeController</tt>.

The user-defined listener function will be called every time the sensor's data is changed.

*Note: Use the* `getSupportedSensors` *function to get a list of supported sensors for each device.*
 
**Example:** Register a listener for the accelerometer sensor
```java 

//register the listener function using the controller
        controller.sensors.accelerometer.registerListener(new SensorDataUpdatedListener<AccelerometerData>() {

            //this method will be called each time accelerometer data is changed
            @Override
            public void onSensorDataChanged(AccelerometerData data) {
                //Handle the accelerometer data change
            }
        });
```


*Note: You can register more that one listener for each type of sensor.*


**Example:** Register two different listeners for the temperature sensor
```swift 
//register the first listener
controller.sensors.temperature.registerListener(temperatureUpdatedUI)
 
//register the second listener
controller.sensors.temperature.registerListener(temperatureUpdatedAnalytics)
   
func temperatureUpdatedUI(data: TemperatureData) {
     let temperature = data.temperature  //use the temperature to update the UI
}
     
func temperatureUpdatedAnalytics(data: TemperatureData) {
     let temperature = data.temperature  //use the temperature for analytics
}
```

Once you have registered all the listeners to the sensors you are interested in, you can connect to the device and turn the sensors on. The listeners' functions will then start to receive data.


**Example:** Turn the accelerometer sensor on
```swift 
 controller.sensors.accelerometer.on()
```


**Example:** Entire flow of connecting to the device and receiving accelerometer data
```swift 
class ViewController: UIViewController, ConnectionStatusDelegate {     
    let controller = MobileEdgeController()
    let sensorTag = SensorTag()

    override func viewDidLoad() {
        super.viewDidLoad()
        controller.delegate = self

        //register the listener function for accelerometer
        controller.sensors.accelerometer.registerListener(accelerometerDataListener)
     
        //connect to the device
        controller.connect(sensorTag)
    }
     
    //this function will be called each time accelerometer data of a sensor is changed 
    func accelerometerDataListener(data:AccelerometerData){
         print("Accelerometer Data")
         print("X = \(data.x)")
         print("Y = \(data.y)")
         print("Z = \(data.z)")
    }
     
    func connectionStatusChanged(deviceName:String, withStatus status:ConnectionStatus){
        switch status{
        case .Connected:
            //turn the accelerometer sensor on once connected to the device 
            controller.sensors.accelerometer.on()
        
        case .Disconnected:
            //Disconnected from the device
            
        case .BluetoothUnavailable:
            //Bluetooth of the mobile device is unavailable
            
        case .DeviceUnavailable:
            //The device is unavailable
        }
    }
```