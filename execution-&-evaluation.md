# execution & evaluation
The related content of execution and evaluation is limited and easy to understand, so we just make a brief introduction here. For more details, you can read the code.

## execution
The main function of [executor](https://github.com/YonghaoHe/LFD-A-Light-and-Fast-Detector/blob/master/lfd/execution/executor.py) is to organize the whole training process: train&val, weights save&load, log print&save and more. Be aware that, we adopt DataParallel for multi-GPU training.

## evaluation
We provider ways of online evaluating models via subclassing [base evaluator](https://github.com/YonghaoHe/LFD-A-Light-and-Fast-Detector/blob/master/lfd/evaluation/base_evaluator.py). Here, a [COCO evaluator](https://github.com/YonghaoHe/LFD-A-Light-and-Fast-Detector/blob/master/lfd/evaluation/coco_evaluator.py) is implemented for reference. For WIDERFACE and TT100K, we evaluate model offline by using the tools provided by authors.