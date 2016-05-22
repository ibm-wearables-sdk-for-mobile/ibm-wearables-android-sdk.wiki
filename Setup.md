
Using the Android Wearables SDK in your project
-----------------------

In order to start using the SDK your Android project you must have two modules: one for the handheld device and the second for the wearable device (`mobile` and `wear` modules).

**Important** If your project doesn't have a `wear` module, please read the official Android documentation on creating a new project that contains `mobile` and `wear` modules.

https://developer.android.com/training/wearables/apps/creating.html#CreateProject

The SDK contains the two `aar` files that you must include in your project. The first `aar` file is for the `mobile` module that contains the entire API, the second `aar` file is for the `wear` module that contains a service for collecting sensor data from the Android Wear device.


#### Adding the dependancy to the SDK in the `mobile` module
Open the `build.gradle` file of your `mobile` module and update it with the following lines:
`build.gradle`:

    repositories {
        flatDir {
            dirs 'libs'
        }
    }

    dependencies {
        compile(name: 'AndroidJSCore-2.0-release', ext: 'aar')
        compile(name: 'mobileedge-mobile', ext: 'aar')
    }


Copy the following files to the `libs` folder of the `mobile` module.

1. https://github.com/ericwlange/AndroidJSCore/releases/download/2.0/AndroidJSCore-2.0-release.aar

2. https://github.com/ibm-wearables-sdk-for-mobile/ibm-wearables-android-sdk/releases/download/1.0pre1/mobileedge-mobile.aar


#### Adding the dependancy to the SDK in the `wear` module.
Open the `build.gradle` file of your `wear` module and update it with the following lines:
`build.gradle`:

    repositories {
        flatDir {
            dirs 'libs'
        }
    }

    dependencies {
        compile(name: 'mobileedge-wear', ext: 'aar')
    }

Copy the following files to the `libs` folder of your `wear` module.

1. https://github.com/ibm-wearables-sdk-for-mobile/ibm-wearables-android-sdk/releases/download/1.0pre1/mobileedge-wear.aar