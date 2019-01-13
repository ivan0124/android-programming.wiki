Step1: **Prerequisites** (Ubuntu 16.04)
* `$ pip install "tensorflow>=1.7.0"`
* `$ pip install tensorflow-hub`
* `$sudo apt install python-pip`
* `$pip install numpy`

Step2:
* `$ git clone https://github.com/googlecodelabs/tensorflow-for-poets-2`
* `$cd tensorflow-for-poets-2`

Step3: **Prepare data for training**
* `$ curl -LO http://download.tensorflow.org/example_images/flower_photos.tgz`
* `$ tar xzf flower_photos.tgz`

Step4: entenr `script` folder, Retrain **mobilnet_1.0_224** model, output file is **retrain_model.bp**
* `$ python retrain.py --image_dir ./flower_photos --output_graph=../tf_files/retrain_model.pb --output_labels=../tf_files/labels_mobilenet_v1_224_retrain.txt --architecture=mobilenet_1.0_224 --bottleneck_dir=../tf_files/bottleneck`

Step5: Convert **retrain_model.pb** to **retrain_model.tflite**, IMAGE_SIZE=224
* `$ tflite_convert \`

`--graph_def_file=./tf_files/retrain_model.pb \`

`--output_file=./tf_files/retrain_model.tflite \`

`--input_format=TENSORFLOW_GRAPHDEF \`

`--output_format=TFLITE \`

`--input_shape=1,${IMAGE_SIZE},${IMAGE_SIZE},3 \`

`--input_array=input \`

`--output_array=final_result \`

`--inference_type=FLOAT \`

`--input_data_type=FLOAT`

Reference: https://tw.saowen.com/a/cc733deed159a5e52dbb3b2ef80331d78a016d6bfb57f7ca9508d198a79d5290