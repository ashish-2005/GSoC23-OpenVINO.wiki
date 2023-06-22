<p align="center">
<img src="https://user-images.githubusercontent.com/71766106/247841107-fc95c7de-0709-4ee8-aa02-f79d54306120.png" />
</p>

The main task is to "read every meter in a frame/image with accuracy". The whole task can be classified as a Computer vision task as all the data we will received in form of images or video.

The task can further be classified into 2 major tasks :
* Detection
* Segmentation

## Detection
First and foremost we need to detect the meter in the frame as there might be one or more than one meters present in a single frame. Detection is one of the most basic computer vision task and there are a lot of approaches to tackle this, for this solution we have chosen Deep Learning because of the immense research and support available for object detection with DL.

In Deep Learning as well there are a lot of models and architecture catering the same purpose of object detection, it's always hard to pick one over the other. However, we have chosen EfficientDet-d0 for detection which is a scalable and efficient object detection model [[1](#References)] and achieves state-of-the-art precision with fewer parameters.

<p align="center">
<img src="https://user-images.githubusercontent.com/71766106/245152449-2939f7c9-b287-4a4b-9617-f04cb1910bc1.png" />
</p>
<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/edfcf6e0-6289-4f3e-baef-fa41d021f960" />
</p>

## Segmentation
Once we detected the meter in the frame and cropped it, the next step is to find scale and pointer and then use this information to calculate reading. For this we used the approach of semantic segmentation, which means we are going to classify every pixel in the image as one of the class which will lead to a segmentation map which can be used to locate pointer and scale hence calculating reading. Again for this there are many models like UNET, DeepLab, FCN etc. We chose UNET as the difference in inference time and accuracy is minimal[[2](#References)].

<p align="center">
<img src="https://github.com/openvinotoolkit/openvino/assets/71766106/45cd4ec8-60ff-49ae-8701-fc5b0548f60c" />
<img src="https://github.com/openvinotoolkit/openvino/assets/71766106/975a5b9e-448c-485e-b23a-420378259ddb" />
</p>

<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/918a67de-b0b6-44dd-9e9a-3f6de990db40" />
</p>

## Calculating reading
Once we get the segmentation map last thing to do is to calculate reading with the provided information for which we first convert the circular meter segmentation to rectangle then calculate pointer location and scale location then relative location to calculate final readings.

<p align="center">
<img src="https://github.com/ashish-2005/GSoC23-OpenVINO/assets/71766106/aefa1f37-5eb9-45f5-a3fd-dce533719abc" width=70%/>
</p>

## References

* [1] EfficientDet: Scalable and Efficient Object Detection (2020)
* [2] Comparison of Deep-Learning-Based Segmentation Models: Using Top View Person Images (2020)
* [3] Automatic Meter Reading from UAV Inspection Photos in the Substation by Combining YOLOv5s and DeeplabV3+, 2022.

