이 예제는 [caffe 설치](install) 후 처음으로 caffe 라이브러리를 사용하는 법을 익히는 hello caffe 예제입니다. 우분투를 기본 플렛폼으로 하여 설명합니다. 윈도우즈 및 맥 이용자께는 죄송하지만 소스 파일은 동일하므로 큰 어려움은 없으실걸로 기대합니다. 

##  예제 파일 준비
### 1. git를 이용해 작업폴더 구축하기 
(이미 만드신 분은 2번으로 넘어가시면 됩니다.)
* 작업하고 싶은 위치에서 caffestudy 프로젝트 파일을 복사해 옵니다. 
```      
   git clone https://github.com/koosyong/caffestudy.git
```
* caffestudy 폴더가 잘 복사되었나 확인합니다. 
```      
   cd caffestudy
```

### 2. ex1_hellocaffe 소스파일 확인
CMakeLists.txt 파일과 main.cpp 파일을 확인합니다.
```      
   cd examples/ex1_hellocaffe
```


### 