두 번째 예제는 Caffe의 기본 구조체인 [Blob](http://caffe.berkeleyvision.org/tutorial/net_layer_blob.html)에 대해서 좀 더 알아보겠습니다. 예제파일은 [요기](https://github.com/koosyong/caffestudy/tree/master/examples/ex2_blob)있습니다. 파일 [준비](https://github.com/koosyong/caffestudy/wiki/hello_caffe#준비)단계는 앞에서 설명했으므로 생략하구요, 바로 소스파일로 들어가 봅시다.  

***
## 소스파일
이번 예제에서는 두 개의 소스파일을 준비했습니다. `ex_blob.cpp`과 `ex_math.cpp` 인데요. CMake에 아직 익숙하지 않으신 분들을 위해서 한 프로젝트에서 두 개의 실행파일을 어떻게 만드는지 간단히 알아볼까요? `CMakeLists.txt`파일을 열어보면 다음과 같습니다. (프로젝트 파일을 여는 방법은 [여기](https://github.com/koosyong/caffestudy/wiki/hello_caffe#소스파일)을 보세요.)
```
   cmake_minimum_required(VERSION 2.8.8)

   project (ex_blob)

   find_package(Caffe)
   include_directories(${Caffe_INCLUDE_DIRS})
   add_definitions(${Caffe_DEFINITIONS})

   add_executable(ex_blob ex_blob.cpp)
   target_link_libraries(ex_blob ${Caffe_LIBRARIES})

   add_executable(ex_math ex_math.cpp)
   target_link_libraries(ex_math ${Caffe_LIBRARIES})
```
척 보시면 아시겠죠? `add_executable()`와 `target_link_libraries()`를 그냥 두 번 써주면 됩니다. 참 쉽죠? 

먼저 첫 번째 `ex_blob.cpp` 파일에서는 blob의 초기화, 재형상화, 난수값 할당, 연산 등을 소개하고요. 특히 CPU에서 또는 GPU에서 선택하여 연산하는 방법과, 실행할 때의 계산 속도 차이를 한번 살펴보도록 하겠습니다. 

두 번째 `ex_math.cpp` 파일에서는 Caffe가 지원하는 blob에서의 연산 종류가 무엇이 있는지 알아보고, 그 중에 몇 가지는 한번 테스트 해보도록 하죠.. 

### 1. blob 초기화 및 데이터 할당
여러분들의 [`ex_blob.cpp`](https://github.com/koosyong/caffestudy/blob/master/examples/ex2_blob/ex_blob.cpp)파일을 한번 열어보세요. 헤더파일 및 선언부는 특별한건 없지만, 나중에 계산 속도를 측정해 보기 위해서 `COMPTIME()` 하나 만들어 봤어요. 
```
   clock_t tStart, tEnd;
   #define COMPTIME(X)          \
   cout << "CompTime of "<< (X) <<": " << (double)(tEnd-tStart)/CLOCKS_PER_SEC<<endl;
```

그럼 `main()`함수 안에 있는 초기화 부분을 먼저 보도록 합시다. 
```
   Blob<Dtype>* const blob = new Blob<Dtype>(20, 30, 40, 50);
```
이 부분은 첫 번째 예제와 같이 n=20, c=30, h=40, w=50 인 blob을 생성했습니다. 한번 생성된 blob은 다음 보시는것처럼 크기를 재형상화(reshaping)할 수 있습니다.
```
   blob->Reshape(50, 40, 30, 20);
```
이것은 나중에 기존에 만들어진 네트워크 모델에다가 새로운 데이터를 넣어서 prediction을 하거나, fine tuning 할 때 유용하게 사용할 수 있으니 잘 봐두세요.

그 다음에는 `UniformFiller`로 균일분포에서 셈플링한 난수를 blob에 채워봅시다.
```
   FillerParameter filler_param;
   filler_param.set_min(-3);
   filler_param.set_max(3);
   UniformFiller<Dtype> filler(filler_param);
   filler.Fill(blob);
```
`UniformFiller`외에도 `Filler`에는 `ConstantFiller`, `GaussianFiller`, `PositiveUnitballFiller`, `XavierFiller` 등이 있습니다. 이름만 보셔도 감이 오시죠? 자세한 정보는 [`Filler.hpp`](https://github.com/BVLC/caffe/blob/master/include/caffe/filler.hpp)를 보세요. ([Filler](https://github.com/koosyong/caffestudy/wiki/Filler)만 다루는 위키페이지를 하나 만들어야겠습니다.)

데이터로 채워진 blob 값을 보고 싶으시죠? 아니면 Filler를 쓰지 않고 각 셀단위로 데이터를 저장하고 싶으세요? 그건 dataset을 다루는 [다음 예제](https://github.com/koosyong/caffestudy/wiki/ex_dataset)에서 같이 알아보도록 하겠습니다.

### 2. blob 초기화 및 데이터 할당

그럼 이제 `hellocaffe` 예제에 사용된 [`main.cpp`](https://github.com/koosyong/caffestudy/blob/master/examples/ex1_hellocaffe/main.cpp) 소스코드를 차례로 살펴보도록 하겠습니다. 

* 헤더파일 및 선언부
```
   #include <stdio.h>

   #include "caffe/caffe.hpp"
   #include "caffe/util/io.hpp"
   #include "caffe/blob.hpp"
   #include "caffe/common.hpp"
   #include "caffe/filler.hpp"

   using namespace caffe;
   using namespace std;
   typedef double Dtype;
```
앞에서 `CMakeLists.txt` 파일에 헤더파일 경로를 추가했기 때문에, caffe관련 헤더파일은 `caffe/` 로 시작하면 됩니다. 그 외 `caffe`, `std` 라이브러리를 위한 `namespace`를 지정하고, 데이터 타입 (`Dtype`) 으로는 `double` 을 사용합니다. caffe 라이브러리는 템플릿으로 구성되어 있어서 이와 같이 임의의 데이터 형태를 선언하고 사용할 수 있습니다.

* blob 생성
```
    Blob<Dtype>* const blob = new Blob<Dtype>(20, 30, 40, 50);
    if(blob){
        cout<<"Size of blob:";
        cout<<" N="<<blob->num();
        cout<<" K="<<blob->channels();
        cout<<" H="<<blob->height();
        cout<<" W="<<blob->width();
        cout<<" C="<<blob->count();
        cout<<endl;
    }
```
[blob](http://caffe.berkeleyvision.org/tutorial/net_layer_blob.html)은 caffe의 기초를 이루는 데이터구조 입니다. 다음 예제에서 자세히 설명하겠지만, 여기서는 간단히 어떻게 생성하는지만 알아보겠습니다. 

blob은 number N x channel K x height H x width W 로 구성된 4차원 배열입니다. Blob 템플릿을 통해 새로운 blob을 생성할 때, 다음처럼 데이터 타입(`Dtype`) 및 크기(20, 30, 40, 50)를 초기화 할 수 있습니다:`new Blob<Dtype>(20, 30, 40, 50)`.

앞의 예제에서는 `blob`은 생성된 blob의 주소값을 가지므로, `blob`이 잘 생성되었다면 null이 아닌 값을 가지므로 `if(blob)`으로 생성여부를 검사할 수 있습니다. 

생성된 blob의 각 차원 영역의 크기는 `num()`,`channels()`, `height()`, `width()`으로 얻을 수 있으며, 볼륨(N x K x H x W)은 `count()`으로 받습니다.
```
   Size of blob: N=20 K=30 H=40 W=50 C=1200000
```
* filler를 이용한 blob 데이터 초기화
```
    FillerParameter filler_param;
    filler_param.set_min(-3);
    filler_param.set_max(3);
    UniformFiller<Dtype> filler(filler_param);
    filler.Fill(blob);
```

filler 역시 다음 예제에서 더 자세히 설명할텐데요, 여기서는 생성된 blob에 임의의 초기값을 할당하는데 사용하였습니다. `UniformFiller`는 주어진 영역 (-3~3) 안에서 균일하게 임의의 값을 생성(균일분포에서 각 값을 샘플링)하여 blob을 모든 요소값을 채웁니다. 

* blob 절대값 합 계산
```
    Dtype expected_asum = 0;
    const Dtype* data = blob->cpu_data();
    for (int i = 0; i < blob->count(); ++i) {
        expected_asum += fabs(data[i]);
    }    
    cout<<"expected asum of blob: "<<expected_asum<<endl;
    cout<<"asum of blob on cpu: "<<blob->asum_data()<<endl;
```

blob은 cpu 또는 gpu 상에서 여러가지 연산을 할 수 있는 기능을 제공합니다. 위의 예제는 blob의 데이터를 불러와서 (`blob->cpu_data();`) 각 요소의 절대값을 모두 합한 `expected_asum` 값과, blob에서 제공하는 절대값의 합을 구하는 기능 (`blob->asum_data()`)을 이용한 결과가 같다는 것을 보입니다. 
```
   expected asum of blob: 1.80006e+06
   asum of blob on cpu: 1.80006e+06
```
위의 예제에서, `blob->cpu_data();`에서 굳이 왜 cpu를 명시하는지, 그럼 gpu 위에서는 어떻게 계산을 하는지, cpu와 gpu의 계산 속도 차이는 얼마나 되는지 등이 궁금하시죠? 그건 다음 예제에서 blob의 다른 기능들과 함께 설명하도록 하겠습니다. 