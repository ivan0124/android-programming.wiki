Step1: **Prerequisites** (Ubuntu 16.04)
* `$ pip install "tensorflow>=1.7.0"`
* `$ pip install tensorflow-hub`
* `$sudo apt install python-pip`
* `$pip install numpy`

Step2:
* `$ git clone https://github.com/ivan0124/tensorflow-for-poets-2.git`
* `$cd ./tensorflow-for-poets-2/scripts`

Step3: **Prepare data for training**
* the retrain data are in the **flower_photos** folder

OR generate your own data 

* [[How to use ffmpeg generating image data]]

Step4: Retrain **mobilenet** model with **flower_photos** data
* Run the script `retrain_flower_data.sh`

Step5: Get the retrained **model** and **label** files
![result link](https://github.com/ivan0124/android-programming/blob/master/images/TF_20190113_1.png)

Step6: Add your retrained **model** and **label** files to Android App
* Please check [[How to install TensorFlow Lite Camera Demo App]]
![result link](https://github.com/ivan0124/android-programming/blob/master/images/TF_20190113_2.png)

Reference: https://tw.saowen.com/a/cc733deed159a5e52dbb3b2ef80331d78a016d6bfb57f7ca9508d198a79d5290