Steps to build the app

****Create the project****
* create Android module
* create Core module
* write initial setup
* include Kotlin dependencies such as Kapt

**Plan architecture**
* What the app is doing
* Write main components for each task

**Generate required api keys**
* Create a new project in Google api console
* Generate debug and production keys
 * Map, and places keys
 * Google awarness
 * Keys are registered for our packages


**MVP pattern**

We write the initial presenter to handle our view. Our presenter is in the Android module, so instead of using Dependency Injection directly, the view creates a compound module and passes it to the presenter. Through testing is easy to make the module by including mock objects, and in the Android module we are using Android Annotations, so all those `bean` dependencies are packaged and send to the presenter


**Volume storage**

The app starts with core functionality to save and get back levels in a given session.
* Test in our core module
* Include supported Android code to implement storage interface
* Test in device the levels can be added, and kept even when rebooting


**Volume control**

We implement functionality to turn all volume levels off, and restore them
* Create core functionality to do so by using an interface to emulate volume goes off and back 
* From `Volume Storage` we ensure to save previous volume
* We provide supported functionality to turn volume on an off in the device


**Location**

We need to access user's geolocation, and also figure out the current address
* We write core interfaces for network, location permission, and location tracking
* We emulate the user's location, and we test being online or offline. Also ensuring that user provides permission to access her location
 * User should not have address tracking if not online, or permission is not granted
* We implement Android functionality for network, location permission, and tracking interfaces
* We test in our device by granting location access, being online, and offline. We test the other factors why address tracking shouldn't work

**Databinding**

we write an initial ViewModel class which is used for DataBinding. We start first by testing our Address tracking works. This is also important to work also in our core module

**Fence modeling**

We write the initial modeling for fences. This modeling is used later in Android module which instructs how `Google Awareness` should start a compound fence
* Models needed: Headphone, Location, and Time fence wrapped in VolumeFence
* All fences mentioned exist in `VolumeFence` and all of them have a flag which ensures if they are active or inactive, including VolumeFence. 
* We write a validator util to ensure any of the fences can be valid and part of VolumeFence. If there are no child fences valid, then VolumeFence must be inactive
* For TimeFence we also write extensions which support displaying date formatted strings

**Fencing VM**
What we have done previously requires now to work through our ViewModel. Our application should provide a default VolumeFence embedded in the Presenter's own module which is mentioned in `MVP Pattern`. Our ViewModel must make use of that fence, and we can write tests to update the ViewModel, and see changes happening in the VolumeFence. Once this is done, then we can start testing the app and see the initial results in VolumeFence be displayed, and changed by us.

Once VolumeFence is valid and ready there should be a button to run it, or another one to just cancel our changes. So when the fence is run, then it's saved. When the fence changes are canceled, then the fence changes are not stored.

Storing VolumeFence helps if the phone is rebooted, and the fence should be active again