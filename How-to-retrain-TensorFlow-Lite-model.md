Step1: **Prerequisites**
* `$ pip install "tensorflow>=1.7.0"`
* `$ pip install tensorflow-hub`
* `$sudo apt install python-pip`
* `$pip install numpy`

Step2:
* `$ git clone https://github.com/googlecodelabs/tensorflow-for-poets-2`
* `$cd tensorflow-for-poets-2`

Step3:
* `$ curl -LO http://download.tensorflow.org/example_images/flower_photos.tgz`
* `$ tar xzf flower_photos.tgz`

Step4: Tetrain **mobilnet_1.0_224** model, output file is **a.bp**
* `$ python -m scripts.retrain --image_dir ../flower_photos --output_graph=tf_files/a.pb --output_labels=tf_files/a.txt --architecture=mobilenet_1.0_224`

Step5: convert **a.pb** to **a.tflite**, IMAGE_SIZE=224
* `$ tflite_convert \
--graph_def_file=./tf_files/a.pb \
--output_file=./tf_files/a.tflite \
--input_format=TENSORFLOW_GRAPHDEF \
--output_format=TFLITE \
--input_shape=1,${IMAGE_SIZE},${IMAGE_SIZE},3 \
--input_array=input \
--output_array=final_result \
--inference_type=FLOAT \
--input_data_type=FLOAT`

Step5-1: Training with a different module is easy: Just pass the **--tfhub_module** flag with the module URL, for example:
* `python retrain.py --image_dir ./flower_photos \
    --tfhub_module https://tfhub.dev/google/imagenet/mobilenet_v2_100_224/feature_vector/`