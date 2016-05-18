
Using the Android Wearables SDK in your project
-----------------------

In order to start using the SDK your android project should have two modules one for handheld device and the second for wearable device (`mobile` and `wear` modules).

**Important** If your project doesn't have a `wear` module, please read the official android documentation of creating new project that contains `mobile` and `wear` modules.
https://developer.android.com/training/wearables/apps/creating.html#CreateProject

The SDK contains of two `aar` files that you should include in your project. First aar file is for the `mobile` module that contains all the API, the second `aar` file is for the `wear` module that contains service for collecting sensor data from android wear device.


#### Add dependancy to the SDK in `mobile` module



#### Add dependancy to the SDK in `wear` module



