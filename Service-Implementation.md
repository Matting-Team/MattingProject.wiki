# Overall Architecture of Our Service
>본 서비스는 Client - Server Architecture를 통해 원격으로 Matting Service를 제공합니다. 덕분에 이용자는 하드웨어의 성능과 관계없이 이미지의 전경을 추출하고, 특별한 프로세스를 수행하는 것이 가능합니다.

## 1. Server Side
>본 서비스는 Flask & Apache를 이용한 웹서버와 HTML, CSS를 이용한 웹 클라이언트로 구현되어 있습니다.
* ## Flask
<img src="https://user-images.githubusercontent.com/30641096/120058279-be8c1680-c084-11eb-9248-fbe24d09dd0f.png" width="500" height="200">

> What is Flask?: 파이썬을 통한 웹사이트, API 서버를 만드는데 특화된 Python Web Framework. Docker나 Kubenetes와 접목하여 이용되기도 한다.

> Pros of Flask
> * 입문이 쉽다.
> * 복잡한 코드의 구현 없이 서버를 구현할 수 있다.
> * 배포가 간편하다.

> Flask는 Python을 통해 손쉽게 서버의 구축을 가능하게 만들어줍니다. Pytorch로 구현된 Matting Network는 본 Flask 서버 내부에 저장되어 있으며, 사용자가 작업 요청을 수행했을 때, 그에 알맞는 결과를 전송해주는 역할을 수행합니다. 


* ## Apache
<img src="https://user-images.githubusercontent.com/30641096/120058243-897fc400-c084-11eb-96e5-1e03dc036017.png" width="500" height="300">

> Apache HTTP Server는 아파치 소프트웨어 재단에서 제공하는 웹서버 프로그램입니다. 현재 세계에서 가장 많이  이용되고 있는 웹서버 프로그램입니다.

> Pros of Apache
> * 다양한 추가기능
> * 구축이 간단함

* ## Google Cloud Platform
<img src="https://user-images.githubusercontent.com/30641096/120058188-2a21b400-c084-11eb-80d6-823b195be369.png" width="500" height="300">

> AWS 딥러닝 인스턴스가 유료화 된 상황에서 Google Cloud Platform은 좋은 대체제로 작용하였습니다.
## 2. Client Side
* ## Vue
>Vue는 JSP 이미지 처리 라이브러리로, 다양한 기능을 제공합니다.

* ## HTTP WebPage
>모바일 환경도 지원
