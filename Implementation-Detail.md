구현에 대한 정보
1. [Our Service](https://github.com/Matting-Team/MattingProject/wiki/Service-Implementation)
> 저희가 구현한 서비스에 대한 설명을 포함하고 있습니다.
* Matting 기능을 제공하는 Website의 구현 과정, 내용
* Website 디자인에 대한 설명

2. [Model Detail](https://github.com/Matting-Team/MattingProject/wiki/Model-Detail)
> 서비스 제공에 이용되는 딥러닝 모델에 대한 설명을 포함하고 있습니다.
* Semantic Feature와 Structure Feature의 합성을 통해 Matting을 수행합니다.
* 총 3가지 모델을 디자인 하였습니다.
> 1. Custom Encoder구조를 통해 Semantic 정보를 추출하고, Attention Module을 추가한 Matting.
> 2. Pretrained MobileNetv2를 통해 Semantic 정보를 추출한 Matting.
> 3. Pretrained MobileNetv2를 통해 Semantic 정보를 추출하고, Attention Module을 추가한 Matting.
3. Etc
> 서비스, 모델 외부적인 추가 정보를 포함하고 있습니다.
> 1. 이용한 Open Source, library에 대한 정보를 포함합니다.