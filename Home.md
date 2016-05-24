# What the SDK does
## Device Connectivity

 - Provides a connectivity layer for Bluetooth Smart (also known as Bluetooth Low Energy or BLE) devices.
 - Facilitates easy retrieval of raw data from the devices sensors.
 - Currently, Android Wear devices are supported. You may however utilize the SDK to develop your own connector to a different type of  Bluetooth Smart  device.

## Data Interpretation

Utilize the SDK to build custom interpretation algorithms in order to identify different types of user and environment behavior.

## Gesture Recognition	
Uses a cloud service to analyze a recorded flow of data and generate an algorithm for identifying when the recorded gesture takes place.

***Secure your free access to the Gesture Recognition cloud service by registering now at: http://wearables.mybluemix.net/***.


# Repository Structure

The repository contains the following components:

##### Android Wear SDK (`mobileedge-mobile` and `mobileedge-wear` modules)

The `mobileedge-mobile` module contains all the APIs for connecting and interpreting data from the wearable device.
The `mobileedge-wear` module contains a service that collects the data from the watch and sends it to the phone.
##### Demo application (demo-mobile and demo-wear modules)
The `demo-mobile` module contains an application that displays simple operations using the SDK (connecting to Android Wear device and receiving accelerometer data).
The `demo-wear` module contains a simple empty `wear` activity that uses the `mobileedge-wear` service.
##### Record application (record-mobile and record-wear)
The `record-mobile` module contains an application for recording gestures using the Android Wear device. After recording, you will be able to use the SDK to detected the recorded gestures in your application.
The `record-wear` module uses only the `mobileedge-wear` service (no UI Activity).