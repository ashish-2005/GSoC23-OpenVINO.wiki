<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/09b9a74f-4990-4495-9e9d-427b72095b0a" alt="Black-Box TinyGAN" width=30%/>
</p>

Since we have now discussed the solution approach, the next step would be to build and train a model for our use case. As discussed earlier, we will choose EfficientDet-d0 for detection and UNET for segmentation. We will use TensorFlow as the Deep Learning framework.

Both models has been trained on PaddlePaddle's meter dataset, you can access them from here:
* [Detection](https://bj.bcebos.com/paddlex/examples/meter_reader/datasets/meter_det.tar.gz)
* [Segmentation](https://bj.bcebos.com/paddlex/examples/meter_reader/datasets/meter_seg.tar.gz)
* [Test images](https://bj.bcebos.com/paddlex/examples/meter_reader/datasets/meter_test.tar.gz)

## Detector Training

<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/8d62ce00-cc8a-4113-a1c3-e8212e358d0c" width=40%/>
</p>

We used EfficientDet from Tensorflow's model garden. It is an open-source project that provides all the tools required to build and train a model from scratch in TensorFlow. You can choose from a variety of model architectures available on [TF's model zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md#tensorflow-2-detection-model-zoo).

You can follow training code and steps [here](https://github.com/ashish-2005/GSoC23-OpenVINO/blob/master/training-notebooks/detector_training.ipynb).

### Training on custom data
To train on your custom data all you need to do is to convert your data into supportable format ie. a CSV file with columns `'filename','width','height','class','xmin','ymin','xmax','ymax'` in same sequence. Rest of the code and steps remains same as per the above mentioned notebook.

## Segmentor Training

<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/321ce437-64e2-4b14-a67f-964d13c1b852" width=30%/>
</p>

We have used UNET from [Segmentation-Model](https://github.com/qubvel/segmentation_models). Segmentation-Model is an open source Python library that contains TensorFlow implementations of the most famous segmentation models like UNET, FPN, PSPNet, and LinkNet.

You can follow the training code and steps [here](https://github.com/ashish-2005/GSoC23-OpenVINO/blob/master/training-notebooks/segmentor_training.ipynb).

### Training on custom data
Since most metres have different shapes, sizes, and features, it's recommended to retrain the model with your own dataset featuring your type of metres.\
To train on you custom data all you need are two directories containing images and segmentation maps/annotation maps separately. Then convert them to data with `load_image` function. The Rest of the code and steps remain the same as per the above mentioned notebook.