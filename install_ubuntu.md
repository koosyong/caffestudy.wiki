## 1. 영문 설치 가이드

[우분투 14.04에서의 Caffe 설치 (영어)](https://github.com/BVLC/caffe/wiki/Ubuntu-14.04-VirtualBox-VM)

안내: CPU 사용자인 경우 링크된 페이지 내 본문 중 Install build essentials: 부분 이후 바로 Install dependencies:부터 수행해나가야 함

## 2. 한글 설치 가이드 (CPU 버젼)

# Caffe 설치 성공한 환경
   * AWS(Amazon Web Service) EC2 인스턴스 (g2.xlarge)
   * Ubuntu 14.04
   * CPU (모델명 미조사)

* 우분투를 설치한다. (Kubuntu 권유)
http://cdimage.ubuntu.com/kubuntu/releases/trusty/release/kubuntu-14.04.1-desktop-amd64.iso
* 빌드 에센셜 설치:
  * `sudo apt-get install build-essential`
* 의존성 라이브러리 설치:
  * `sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libopencv-dev libboost-all-dev libhdf5-serial-dev protobuf-compiler gfortran libjpeg62 libfreeimage-dev libatlas-base-dev git python-dev python-pip libgoogle-glog-dev libbz2-dev libxml2-dev libxslt-dev libffi-dev libssl-dev libgflags-dev liblmdb-dev python-yaml`
  * `sudo easy_install pillow`
* Caffe 다운로드:
  * `cd ~`
  * `git clone https://github.com/BVLC/caffe.git`
* Caffe를 위한 파이썬 라이브러리 설치:
  * `cd caffe`
  * `cat python/requirements.txt | xargs -L 1 sudo pip install`
* 두가지의 심볼릭 링크를 생성시킴:
  * `sudo ln -s /usr/include/python2.7/ /usr/local/include/python2.7`
  * `sudo ln -s /usr/local/lib/python2.7/dist-packages/numpy/core/include/numpy/ /usr/local/include/python2.7/numpy`
* `Makefile.config`을 복사해 생성함:
  * `cp Makefile.config.example Makefile.config`
  * `nano Makefile.config`
    * 다음이 있는 줄을 찾아 #를 지워 주석을 풀어줌 `# CPU_ONLY := 1`  (In a virtual machine we do not have access to the the GPU)
    * `PYTHON_INCLUDE`의 밑에서, `/usr/lib/python2.7/dist-packages/numpy/core/include`를 다음으로 바꿔줌. `/usr/local/lib/python2.7/dist-packages/numpy/core/include` (i.e. `/local`를 더해주는 것.)
* Caffe 컴파일:
  * `make pycaffe`
  * `make all`
  * `make test`
* ImageNet Caffe 모델과 레이블 파일을 다운로드함:
  * `./scripts/download_model_binary.py models/bvlc_reference_caffenet`
  * `./data/ilsvrc12/get_ilsvrc_aux.sh`
* [비필수] `python/classify.py` 파일의 안에 `--print_results` 옵션을 추가해줌
  * 이때, `https://github.com/jetpacapp/caffe/blob/master/python/classify.py` (version from 2014-07-18) 를  `https://github.com/BVLC/caffe/blob/master/python/classify.py`와 비교하며 참고함
* 새끼고양이 이미지에 대해 ImageNet 모델을 돌려 설치가 잘 되었는지를 검사함:
  * `cd ~/caffe` (or whatever you called your Caffe directory)
  * `python python/classify.py --print_results examples/images/cat.jpg foo`
  * 정상 결과: `[('tabby', '0.27933'), ('tiger cat', '0.21915'), ('Egyptian cat', '0.16064'), ('lynx', '0.12844'), ('kit fox', '0.05155')]`
* MNIST 필기체 숫자 데이터세트에 대한 훈련 스크립트를 실행해 정상 설치를 검사함:
  * `cd ~/caffe` (or whatever you called your Caffe directory)
  * `./data/mnist/get_mnist.sh`
  * `./examples/mnist/create_mnist.sh`
  * `./examples/mnist/train_lenet.sh`
* 추가정보는 http://caffe.berkeleyvision.org/gathered/examples/mnist.html 를 보십시요...

## 3. 한글 설치 가이드 (GPU 버젼)

추후 작성 예정...

> 미주. Anaconda는 Path 설정이 능숙하신 분이 아니면 Caffe 활용용도에 있어 설치를 권장하지 않습니다.
