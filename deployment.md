# deployment
Currently, we only support deployment of TensorRT which is widely used in productions.
You are encouraged to read the two source code files: [build_engine](https://github.com/YonghaoHe/LFD-A-Light-and-Fast-Detector/blob/master/lfd/deployment/tensorrt/build_engine.py) and [inference](https://github.com/YonghaoHe/LFD-A-Light-and-Fast-Detector/blob/master/lfd/deployment/tensorrt/inference.py). 

Here, pre-process and post-process are not included, only forward is performed by inference engine. Actually, pre-process (mainly image normalization) can be merged into inference. But post-process (mainly NMS) should be implemented individually.

In the future, we may provide deployment for other platforms.