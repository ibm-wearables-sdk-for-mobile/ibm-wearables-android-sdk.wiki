
Using the Android Wearables SDK in your project
-----------------------

In order to start using the SDK your android project should have two modules (`mobile` and `wear` modules).

**Important**! please read the official android documentetion of creating new project that contains `mobile` and `wear` modules.
https://developer.android.com/training/wearables/apps/creating.html#CreateProject

The SDK contains two `aar` files that you should include in your project. First aar file is for the `mobile` module that contains all the API, the second `aar` file is for the `wear` module that contains service for collecting sensor data from android wear device.


#### Add `wear` module to your project