Step1: **Install Android Studio**
* [[How to install Android Studio on Ubuntu 16.04]]

Step2: Make sure **SDK build-Tools**, **SDK Tools**, **NDK** are installed 
* [[How to install and make sure SDK, NDK version]]

Step3: **Install Bazel**
* [[How to installing Bazel on Ubuntu 16.04]]

Step4: **Download** "TensorFlow Lite Camera Demo App"
* `$git clone https://github.com/ivan0124/tensorflow.git`
* `$cd tensorflow`

Step5:Launch Android Studio and **select Demo App**
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_1.png)

Step6:Select on file and **build Bundle** ([[Build Bundle Trouble Shooting]])
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_2.png)

Step7: **Build Bundle Success**
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_5.png)

Step8: **Build APK**
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_6.png)

Step9: **Build APK Success**
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_8.png)

Step10: **Install APK Success**
* `$ adb install -r app-debug.apk`
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190113_AD_9.png)

Step11: **Run APK**

![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190106_TF_4.png)
