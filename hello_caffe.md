이 예제는 [caffe 설치](install) 후 처음으로 caffe 라이브러리를 사용하는 법을 익히는 hello caffe 예제입니다. 우분투를 기본 플렛폼으로 하여 설명합니다. 윈도우즈 및 맥 이용자께는 죄송하지만 소스 파일은 동일하므로 큰 어려움은 없으실걸로 기대합니다. 

##  예제 파일 준비
### 1. Git를 이용해 작업폴더 구축하기 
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
첫 예제인만큼 한 줄 한 줄 같이 살펴보겠습니다. 다음 예제부터는 새롭게 추가된 부분만 살펴보도록 하겠습니다. 
* 본 프로젝트를 컴파일 하기 위한 cmake 최소버전을 명시 합니다.  
```
   cmake_minimum_required(VERSION 2.8.8)
```
* 프로젝트 이름을 hellocaffe로 정합니다. 
```
   project (hellocaffe)
```
* caffe를 설치할 때 자동으로 설정되는 라이브러리 및 헤더파일 페키지를 찾습니다. 
```
   find_package(Caffe)
```
* 본 프로젝트에 caffe 헤더파일이 있는 경로를 삽입합니다. 설치한 플렛폼 별로 caffe 디렉토리 경로는 Caffe package 안에 정의된 Caffe_INCLUDE_DIRS 변수에 저장되어 있습니다. 
```
   include_directories(${Caffe_INCLUDE_DIRS})
```
* 그 외 컴파일에 필요한 사전정의 값들을 읽어옵니다.
```
   add_definitions(${Caffe_DEFINITIONS})
```
* 실행파일을 만들 때 필요한 정보를 알려줍니다. 여기서 실행파일 이름은 hellocaffe로 하였고, 실행파일을 생성하기 위한 소스 파일로는 main.cpp 파일이 있습니다.
```
   add_executable(hellocaffe main.cpp)
```
* 프로젝트를 컴파일하고 빌드하기 위한 라이브러리들을 알려줍니다. 이 역시 Caffe package 안에 사전정의된 Caffe_LIBRARIES 변수를 추가하면 됩니다.
```
   target_link_libraries(hellocaffe ${Caffe_LIBRARIES})
```

## 컴파일 및 프로그램 실행
### 1. CMake를 이용해 컴파일 및 빌드하기
* 원하시는 위치에 build 파일들을 생성할 폴더를 만듭니다. 본 예제에서는 프로젝트 폴더 caffestudy/examples/ex1_hellocaffe 안에 생성한다고 가정합니다. (혹시 나중에 Git으로 소스를 올려주실 분은 build 폴더는 삭제하고 올려주시기 바랍니다.)
```
   mkdir build & cd build
```

## 소스파일을 살펴봅시다.

### 