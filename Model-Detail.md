## 1. Model Implementation
## Model Image
### Model 1
![](https://user-images.githubusercontent.com/30641096/114727245-02e38180-9d79-11eb-83a9-0a2de985b98c.png)

Main Idea --> Structural 정보를 보유하고 있는 Low Level Feature와 Semantic 정보를 포함하고 있는 High Level Feature를 결합하여 Image Matting을 수행

Matting이라는 거대한 Task를 3개의 Sub work로 분할한다.

## * Segment Net
> Segment Net은 MobileNet의 중간 feature, 결과 feature를 추출해냅니다. 물리적으로는 Semantic 정보를 보유하고 있습니다.
## * Feature Extract Net
> Feature Extract Net은 Segment Net과 다른 Branch로써, 얕은 컨볼루션 레이어를 갖고 있습니다. 물리적으로는 Structural 정보를 보유하고 있습니다.
## * Fusion Net

> Encoder Based on DenseNet201

> Loss - L1 Loss, SSIM Loss, Cross-Entropy Loss

# Modules
## * CBAM
> CBAM은 Channel, Spatial 두개 측면의