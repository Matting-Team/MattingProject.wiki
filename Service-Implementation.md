# Overall Architecture of Our Service
>This Project provides Matting Service remotely through Client-Server architecutre.
Thanks to this, users can extract the foreground of an image and perform special processes regardless of hardware performance.

>### This page includes the following:
> * A full description of the implementation of the service
> * A description of the modules, techniques, and reasons used in the server-side implementation.
> * A description of the modules, techniques, and reasons used in the client-side implementation.

## 0. Service Overall
> 위에서 설명드렸듯, 본 프로젝트는 Server-Client Architecture를 채택하고 있습니다.
> Matting Task는 작지 않은 컴퓨팅 파워를 요구합니다. 하지만 서버-클라이언트 구조는 로컬 기기의 성능 한계를 해결해줌으로, 사용자가 사무용 노트북을 이용하여 ppt 자료를 만들거나 모바일 디바이스를 통해 이모지를 만드는 것을 가능하게 만들어줍니다.

## 1. Server Side
>본 서비스는 Flask & Apache를 이용한 웹서버와 HTML, CSS를 이용한 웹 클라이언트로 구현되어 있습니다.
* ## How Server Works

> 사용자는 Flask에 접근하기 전 Apache 서버에 먼저 연결되게 됩니다. Apache는 웹서버로서 하나의 클라이언트의 요청을 해결하는데 최적화 된 Flask의 단점을 해소시켜 줍니다.
>하지만, Apache와 Flask를 단순하게 갖다 붙인다고 상호 의사소통이 진행되는 것은 아닙니다.
> 그림에는 표현되지 않았지만, 의사소통을 위해서는 웹서버-파이썬 앱의 통신을 위해 만들어진 WSGI를 이용하는 것이 필요합니다.

* ## Flask
<img src="https://user-images.githubusercontent.com/30641096/120058279-be8c1680-c084-11eb-9248-fbe24d09dd0f.png" width="500" height="200">

> What is Flask?: 파이썬을 통한 웹사이트, API 서버를 만드는데 특화된 Python Web Framework. Docker나 Kubenetes와 접목하여 이용되기도 한다. 해외 대형 사이트들도 Flask를 채택하고 있습니다.

> Pros of Flask
> * 입문이 쉽다.
> * 복잡한 코드의 구현 없이 서버를 구현할 수 있다.
> * 배포가 간편하다.

> Flask는 Python을 통해 손쉽게 서버의 구축을 가능하게 만들어줍니다. Pytorch로 구현된 Matting Network는 본 Flask 서버 내부에 저장되어 있으며, 사용자가 작업 요청을 수행했을 때, 그에 알맞는 결과를 전송해주는 역할을 수행합니다. 

> 하지만 Flask는 한계를 갖고 있습니다. Flask는 단순함을 얻은 대신 타 웹서버 개발 소프트웨어들이 주는 장점이 거의 존재하지 않습니다. 보안, 인증 모두 개발자가 직접 처리해주어야 하며, 다중 사용자가 접속을 할 때 취약점을 갖오 있습니다.
때문에, Apache, nginx와 같은 웹서버를 따로 두는 것이 더 유효합니다.


* ## Apache
<img src="https://user-images.githubusercontent.com/30641096/120058243-897fc400-c084-11eb-96e5-1e03dc036017.png" width="500" height="300">

> Apache HTTP Server는 아파치 소프트웨어 재단에서 제공하는 웹서버 프로그램입니다. 현재 세계에서 가장 많이  이용되고 있는 웹서버 프로그램입니다. 

> Pros of Apache
> * 다양한 추가기능
> * 구축이 간단함

## 2. Client Side
* ## How the Client works

* ## Vue
> Vue는 JSP 이미지 처리 라이브러리로, 다양한 기능을 제공합니다.
> 본 프로젝트에서는 이미지를 다루는 만큼 원하는 영역을 Crop 하는 기능이 필요합니다.
> Vue는 친숙한 Interface를 통해 기능을 제공해줍니다.

* ## HTML WebPage
> 저희는 클라이언트 구현을 위해 HTML을 이용하였습니다. 
> 
> 웹을 이용함으로 데스크톱, 모바일 디바이스를 모두 아우르는 서비스를 제공할 수 있게 되었습니다.