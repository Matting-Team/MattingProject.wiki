## 1. Model Implementation
## Model Image
### Model 1
![](https://user-images.githubusercontent.com/30641096/114727245-02e38180-9d79-11eb-83a9-0a2de985b98c.png)

>Main Idea: Image Matting is performed by combining Low Level Feature with Structural Information and High Level Feature with Semantic Information
The huge task called Matting is divided into 3 sub-works.

## * High-level branch
> The purpose of the high-level branch is simple. Extracting high level features by passing the input to the encoder. Matting Task basically needs semantic information. In particular, in the case of Trimap-free Matting like this project, the degree is stronger. 

>High level Branch is using Encoder implemented with Pretrained DenseNet201 by loading up to depth 3.
The reason for using the pre-trained weights is that it is determined that the classification network based on a huge dataset is specialized in capturing image features.

## * Low level branch
> Unlike the high level branch, the low level branch does not downsample the image. Thanks to this, the image can preserve the structural information as it is. Note that this low-level branch should not be too deep. If the low-level branch deepens, eventually the receptive field broadens and at the same time leads to loss of structure information.
Also, the number of channels is inevitably limited. Since the height and width of the feature are huge, a load occurs in terms of memory.

## * Fusion block
> The role of the fusion block is simple. It is to combine the resulting features of low-level and high-level features. No special module is used, and it can be seen as a general ConvBlock.

## * Training Loss
> Loss - L1 Loss, SSIM Loss
> * L1 loss is a pixel wise loss that is used for various tasks and papers.
> * SSIM Loss is a loss that compares the similarity of the kernel window, and it has been used with various losses to show excellent performance.

## * Training Options
> * Optimizer: Adam, learning rate 0.0001, betas 0.5, 0.999
> * Epoch: 50 Epochs
> * Augmentation: left, right 30 degree rotation, H, V flip

### Model 2

![Model2](https://user-images.githubusercontent.com/30641096/120850601-a2233900-c5b2-11eb-8aab-6139c2ec7d58.png)

> Because the basic structure is taken from Model 1 above, it has a similar physical meaning.

## * Training Loss
> Loss - L1 Loss, SSIM Loss
> * L1 loss is a pixel wise loss that is used for various tasks and papers.
> * SSIM Loss is a loss that compares the similarity of the kernel window, and it has been used with various losses to show excellent performance.

## * Training Options
> * Optimizer: Adam, learning rate 0.0001, betas 0.5, 0.999
> * Epoch: 80 Epochs
> * Augmentation: left, right 30 degree rotation, H, V flip

> Most of them are identical except for the Epoch.

# Modules
## * CWise(Channel wise Attention)

* Channel Attention(from Conbolution Block Attention Module)


> CWise는 채널 기준의 Attention을 제공합니다.
> 이는 Spatial에 대한 정보를 모두 지우고, Channel에 의존한 연산을 수행하게 하고, Activation(대표적으로 Sigmoid)을 통과한 feature를 입력과 곱해줍니다.
> Channel wise attention을 수행하게 되면 곱해주는 feature는 0 ~ 1 사이의 값을 갖게 됩니다.
> 이를 직관적으로 해석해보면, 중요한 feature는 1을, 중요하지 않은 feature는 0에 가까운 값을 갖게 될 것을 알 수 있습니다.
> 덕분에 network는 중요한 channel 위주로 학습을 수행하게 됩니다.


