# Framework

We design a new framework to support LFD implementation. In this page, we make an overall description of our framework and present some key design ideas. This implementation obsorbs some excellent ideas from [mmdetection](https://github.com/open-mmlab/mmdetection), thanks again.

In the beginning, the workflow is given below:


***

## data pipeline
data pipeline provide main functionalities including packing data, data sampling (dataset), augmentation and data loading. This part is crucial for training efficiency, because the speed of data loading is the bottleneck in many training cases. To this end, our data pipeline has the following key features:
* easily adapt to any annotation formats by writing your own annatation parsers
* free of any training frameworks, like PyTorch, MXNet, for easy porting
* support multiple dataset types for highly efficiency data accessing
* libjpeg-turbo is adopted for very fast decoding
* multi-threading for sufficiently taking advantages of multi-cores

