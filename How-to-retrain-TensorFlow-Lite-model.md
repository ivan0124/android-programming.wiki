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

Step4: Tetrain mobilnet_1.0_224 model
* `$ python -m scripts.retrain --image_dir ../flower_photos --output_graph=tf_files/a.pb --output_labels=tf_files/a.txt --architecture=mobilenet_1.0_224`

Step5:
* `$ python retrain.py --image_dir ./flower_photos`

Step5-1: Training with a different module is easy: Just pass the **--tfhub_module** flag with the module URL, for example:
* `python retrain.py --image_dir ./flower_photos \
    --tfhub_module https://tfhub.dev/google/imagenet/mobilenet_v2_100_224/feature_vector/`