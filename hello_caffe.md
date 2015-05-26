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

### 2. CMakeLists.txt 파일 
본 예제에서는 (그리고 앞으로도) CMake를 이용해서 프로젝트를 구축할것 입니다. [CMake](http://www.cmake.org/)에 대한 설명은 생략하도록 하겠습니다. 잘 모르셔도 예제가 어렵지 않으니 따라오면서 익히시면 됩니다. 우선 hellocaffe 프로젝트를 정의한 [CMakeLists.txt](https://github.com/koosyong/caffestudy/blob/master/examples/ex1_hellocaffe/CMakeLists.txt) 파일을 열어보겠습니다. 
```      
   cd examples/ex1_hellocaffe
   gedit CMakeLists.txt
```
몇 줄 안되는 정의를 한 줄 한 줄 같이 살펴보겠습니다. 
```
   cmake_minimum_required(VERSION 2.8.8)
```
   project (hellocaffe)

   find_package(Caffe)
   include_directories(${Caffe_INCLUDE_DIRS})
   add_definitions(${Caffe_DEFINITIONS})

   add_executable(hellocaffe main.cpp)
   target_link_libraries(hellocaffe ${Caffe_LIBRARIES})
```


### 