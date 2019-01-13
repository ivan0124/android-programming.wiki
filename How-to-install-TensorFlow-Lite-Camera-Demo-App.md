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

Step5: **Setup build environment**
* `$./configure`
![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190601_TF_3.png)

Step6: **Build APK**
* `bazel build --cxxopt=--std=c++11 //tensorflow/lite/java/demo/app/src/main:TfLiteCameraDemo --config=android_arm64 --cpu=arm64-v8a --fat_apk_cpu=arm64-v8a`

Step7: **Install APK**
* `adb install -r bazel-bin/tensorflow/lite/java/demo/app/src/main/TfLiteCameraDemo.apk`

Step8: **Run APK**

![result link](https://github.com/ivan0124/android-programming/blob/master/images/20190106_TF_4.png)
