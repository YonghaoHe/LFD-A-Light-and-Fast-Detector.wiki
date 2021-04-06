# Experiments
In this page, we will record all experiments for pursuing better performance. 

All experiments are divided into two categories:
* select a better existing options, like which loss to use
* run new ideas

You may acquire what you want here.

**Notice: we can not guarantee that all experiments are well organized and fair enough, please read with your minds**

## GFocalLoss vs FocalLoss (2021.03.10)
As we know, [GFocalLoss](https://arxiv.org/pdf/2006.04388.pdf) is proposed to improve one-stage anchor-free detectors like FCOS. In this experiment, we compare QFL (classification part in GFL) to FL. 

* Dataset: WIDERFACE
* Model: XS (with FL) and XS-QFL (with QFL)
> other settings are the same

Model Version|Easy Set|Medium Set|Hard Set
------|--------|----------|--------
**WIDERFACE-XS**|0.866 |0.877 |0.839
**WIDERFACE-XS-QFL**|0.866 |0.880 |0.841

We can observe that QFL performs slightly better than FL. 
**QFL may substitute FL in classification.**


## GrayRange vs NoGrayRange (2021.03.13)
In LFD, there is a parameter `gray_range_factors` to control gray ranges for each head. Each head is responsible for detecting a certain range of objects, for example, the first head in LFD_XS (on WIDERFACE) is assigned range of [4, 20]. Gray ranges are near but not in head ranges, say [3,4)&(20,22] against [4, 20]. Objects fall in gray ranges are not learned (ignored) by related heads. A simple explanation: objects in gray ranges are hard samples for heads, and will destroy gradients. 

* Dataset: WIDERFACE
* Model: XS (`gray_range_factors=(0.9, 1.1)`) and XS-w/o-GrayRange (`gray_range_factors=(1.0, 1.0)`)
> other settings are the same

Model Version|Easy Set|Medium Set|Hard Set
------|--------|----------|--------
**WIDERFACE-XS**|0.866 |0.877 |0.839
**WIDERFACE-XS-w/o-GrayRange**|0.843 |0.860 |0.834

We can observe that the performance is evidently improved with gray ranges. But in this case, we only tried `gray_range_factors=(0.9, 1.1)`, maybe other settings, say `gray_range_factors=(0.8, 1.2)`, can result in better performance, so you can tune this in your own tasks.

**Using gray ranges is strongly recommended!**

## FCN-style vs FPN-style (2021.04.01)
TBD