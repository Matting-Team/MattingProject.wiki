# Overall Architecture of Our Service
>This Project provides Matting Service remotely through Client-Server architecutre.
Thanks to this, users can extract the foreground of an image and perform special processes regardless of hardware performance.

>### This page includes the following:
> * A full description of the implementation of the service
> * A description of the modules, techniques, and reasons used in the server-side implementation.
> * A description of the modules, techniques, and reasons used in the client-side implementation.

## 0. Service Overall
> As explained above, this project adopts Server-Client Architecture.
> Matting Tasks require modest computing power. However, the server-client structure solves the performance limitations of local devices, making it possible for users to create ppt materials using office laptops or create emojis through mobile devices.

## 1. Server Side
> This service is implemented as a web server using Flask & Apache and a web client using HTML and CSS.
* ## How Server Works

> Users will first connect to the Apache server before accessing Flask. As a web server, Apache solves the shortcomings of Flask, which is optimized to resolve a single client's request.
> However, simply sticking Apache and Flask together doesn't make them communicate with each other.
> It is not shown in the picture, but for communication, it is necessary to use WSGI, which is made for communication between the web server and the Python app.

* ## Flask
<img src="https://user-images.githubusercontent.com/30641096/120058279-be8c1680-c084-11eb-9248-fbe24d09dd0f.png" width="500" height="200">

> What is Flask?: Python Web Framework specialized for creating websites and API servers through Python. It is also used in conjunction with Docker or Kubenetes. Large overseas sites are also adopting Flask.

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
![page](https://user-images.githubusercontent.com/30641096/121773840-ab676380-cbb9-11eb-917b-da278f3f2e0d.png)

* ## Crop(Image Process)
![Vue Crop](https://user-images.githubusercontent.com/30641096/121773857-bcb07000-cbb9-11eb-99ce-44c17a61269c.png)

> In this project, you need the ability to crop the desired area as much as you handle the image.
> We used the Vue library to implement Crop. Vue is a JSP image processing library that provides a variety of features.
> Vue provides convenient features through a familiar interface.

> Crop에는 두가지 종류가 존재합니다.
> * A method of cropping while enlarging and moving an image in a fixed shape
> * A method of cropping while moving and enlarging a frame in a freeform shape


* ## HTML WebPage
> 저희는 클라이언트 구현을 위해 HTML을 이용하였습니다. 
> 웹을 이용함으로 데스크톱, 모바일 디바이스를 모두 아우르는 서비스를 제공할 수 있게 되었습니다.

> ### Web page

>
>