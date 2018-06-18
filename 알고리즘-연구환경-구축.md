DeepLearningOnJetson 위키에 오신 것을 환영합니다.
여기서는 NVIDIA 사의 Jetson TX2에서 딥러닝 알고리즘을 돌리기 위해 필요한 정보를 모아놓은 곳입니다.
위키를 작성하면서 참고한 링크도 모두 포함했으니 공부하시는데 많은 도움 되기를 바랍니다.

# 알고리즘 연구환경 구축
## OS 및 기본 SW 설치
### Ubuntu 16.04.04 LTS 설치
* 기존 윈도우 시스템의 안정적인 운용을 위해 별도의 하드에 우분투를 설치하는 것이 안정적인 운용이 가능하다.
* 데스크탑용 우분투를 다운로드한다.<br />https://www.ubuntu.com/download/desktop
* 우분투 설치를 위해 USB를 부팅가능하도록 만든다.<br />https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows?_ga=2.252068618.2004108082.1514558137-364398367.1514558137#0
* 설치할 때 'Swap' 영역은 16GB, '/' 영역은 32GB, '/home' 영역은 HDD의 나머지를 할당한다.
  * MATLAB과 같이 무거운 프로그램을 설치할 예정이라면 '/'영역의 크기를 여유롭게 할당해야 함.
  * 이때 '/boot' 파티션을 할당하게 되면 컴퓨터 부팅 시에 부트로더가 실행되어 기존의 OS와 Ubuntu를 선택하는 화면이 나오게 할 수 있고, 그렇지 않으면 부팅 시에 'F12(메인보드 제조사마다 다름)' 등을 눌러 부팅장치 우선순위를 변경해서 부팅할 OS를 선택할 수 있도록 할 수 있다. 필자는 후자를 선택하였다.
* Ubuntu에서 한글입력이 가능하도록 설정한다.<br />http://hochulshin.com/ubuntu-1604-hangul/

### 업데이트 옵션 변경
* System Setting > Software & Updates > Updates 로 이동
* 안정적인 시스템 운용을 위해 Unsupported updates (xenial-backports) 체크 해제

### 그래픽 드라이버 설치
```
sudo apt-get install nvidia-390
```

### Chrome 설치
아래 명령어를 터미널 창에서 수행한다.
```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

### virtualenv 설치 및 활용 방법 [[참고](https://gist.github.com/Geoyi/d9fab4f609e9f75941946be45000632b)]
* pip 및 Virtualenv 설치
  ```
  sudo apt-get install python-pip python-dev python-virtualenv
  sudo apt-get install python3-pip python3-dev python-virtualenv
  ```

* 가상환경(virtual environment) 생성 (루트 디렉토리 에서 실행하기)
  ```
  virtualenv ENVNAME --python=python3.5
  ```

* 가상환경 활성화
  ```
  source ENVNAME/bin/activate
  ```

* 가상환경 비활성화
  ```
  deactivate
  ```

### git 설치
* GitHub, Unreal Engine, AirSim 등을 활용하기 위하여 우분투에 git을 설치한다.
  ```
  sudo apt-get update
  sudo apt-get install git
  ```

### Pycharm 설치
* Python IDE로 유명한 Pycharm을 설치한다. (markdown도 지원하는 plugin이 공개되어 github 사용에도 유리하다.)
* 터미널 창에서 아래와 같이 입력하여 설치한다. [참고사이트](https://www.jetbrains.com/help/pycharm/install-and-set-up-pycharm.html#linux)
  ```
  sudo snap install pycharm-community --classic
  pycharm-community
  ```


## AirSim 설치
* [GitHub Mirosoft/AirSim 참고](https://github.com/Microsoft/AirSim/blob/master/docs/build_linux.md)


## Jetson TX2 개발을 위한 Jetpack / NVcaffe / DIGITS 설치
### Jetpack 설치
* cuDNN 설치
  * 설치된 CUDA 버전(v9.0)에 맞는 cuDNN(v7.0.5) 다운로드 [링크](https://developer.nvidia.com/cudnn)
    > cuDNN v7.0.5 Runtime Library for Ubuntu16.04 (Deb) <br>
    cuDNN v7.0.5 Developer Library for Ubuntu16.04 (Deb) <br>
    cuDNN v7.0.5 Code Samples and User Guide for Ubuntu16.04 (Deb)
  * cuDNN 설치
    ```
    sudo dpkg -i libcudnn7_7.0.5.15-1+cuda9.0_amd64.deb
    sudo dpkg -i libcudnn7-dev_7.0.5.15-1+cuda9.0_amd64.deb 
    sudo dpkg -i libcudnn7-doc_7.0.5.15-1+cuda9.0_amd64.deb
    ```
   * 아래 코드를 실행하여, 설치가 제대로 되었는지 확인한다. (Test passed!가 출력되면 정상 설치된 것이다.)
     ```
     cp -r /usr/src/cudnn_samples_v7/ $HOME
     cd $HOME/cudnn_samples_v7/mnistCUDNN
     make clean && make
     ./mnistCUDNN
     ```

* 최신 버전(3.2 L4T)을 다운로드 받는다. [링크](https://developer.nvidia.com/embedded/jetpack)
  * JetPaqck 3.2 L4T 기준 설명
  * HOST PC 설치 항목
    * Tegra Graphics Debugger v2.5
    * NVIDIA System Profiler v4.0
    * JetPack Documentation 3.2
    * DevTools Documentation 3.2
    * OpenCV 3.3.1
    * Vision Works 1.6
    * CUDA Toolkit 9.0
  * Jetson TX2 설치 항목
    * VisionWorks 1.6
    * CUDA Toolkit 9.0
    * Compile CUDA Samples 9.0
    * cuDNN Package 7.0
    * TensorRT 3.0
    * OpenCV 3.3.1
    * Multimedia API package 28.2
* [설치안내 링크](https://docs.nvidia.com/jetpack-l4t/index.html#developertools/mobile/jetpack/l4t/3.2/jetpack_l4t_install.htm)에 따라 설치한다.
  * Jetpack을 설치하고 나면 `sudo apt-get update` 수행 시에 오류가 발생한다. 이는 JetPack이 Jetson TX2를 지원하기 위해서 arm64를 지원하도록 ppa를 지정했기 때문으로 보인다. 아직 이 문제는 해결되지 않았으나 NVIDIA에서는 기능상 문제는 없다고 얘기하고 있다. [참고](https://devtalk.nvidia.com/default/topic/1002140/jetson-tx2/apt-get-update-errors/post/5163362/#5163362) 

### Host PC 환경구축
* [참고사이트](https://github.com/dusty-nv/jetson-inference)
  * Jetson TX2를 활용하기 위해 Jetpack 설치방법 부터 Host 개발환경까지 모두 설명이 되어 있다.
  * 2018.4.23. 현재 아래 환경까지 검증이 완료되었다.
  * Jetson TX2 - JetPack 3.2 / L4T R28.2 aarch64 (Ubuntu 16.04 LTS) inc. TensorRT 3.0 RC2
  
* 빌드 Protobuf [참고](https://github.com/NVIDIA/DIGITS/blob/digits-6.0/docs/BuildProtobuf.md)
  * NVcaffe를 사용하기 위해서는 Protobuf3가 빌드되어 있어야 한다.
  * Dependencies
    ```
    sudo apt-get install autoconf automake libtool curl make g++ git python-dev python-setuptools unzip
    ```
  * Protobuf 소스파일 다운로드
    ```
    # example location - can be customized
    export PROTOBUF_ROOT=~/protobuf
    git clone https://github.com/google/protobuf.git $PROTOBUF_ROOT -b '3.2.x'
    ```
  * Protobuf 빌드
    ```
    cd $PROTOBUF_ROOT
    ./autogen.sh
    ./configure
    sudo make "-j$(nproc)"
    sudo make install
    sudo ldconfig
    cd python
    sudo python setup.py install --cpp_implementation
    ```

* NVcaffe 설치 [참고](https://github.com/NVIDIA/DIGITS/blob/digits-6.0/docs/BuildCaffe.md)
  * Dependencies
    ```
    sudo apt-get install --no-install-recommends build-essential cmake git gfortran libatlas-base-dev libboost-filesystem-dev libboost-python-dev libboost-system-dev libboost-thread-dev libgflags-dev libgoogle-glog-dev libhdf5-serial-dev libleveldb-dev liblmdb-dev libopencv-dev libsnappy-dev python-all-dev python-dev python-h5py python-matplotlib python-numpy python-opencv python-pil python-pip python-pydot python-scipy python-skimage python-sklearn 
    ```  
  * NVcaffe 소스파일 다운로드 (caffe 0.15 기준)
    ```
    # example location - can be customized
    export CAFFE_ROOT=~/caffe
    git clone https://github.com/NVIDIA/caffe.git $CAFFE_ROOT -b 'caffe-0.15'
    ```
  * 파이썬 패키지 설치
    ```
    sudo pip install -r $CAFFE_ROOT/python/requirements.txt
    ```
  * 빌드 NVcaffe
    ```
    cd $CAFFE_ROOT
    mkdir build
    cd build
    cmake ..
    make all -j"$(nproc)"
    make install
    make runtest
    ```
  * ~/.bashrc에 경로설정
    ```
    sudo gedit ~/.bashrc
    ```
    아래 경로 추가
    > export CAFFE_ROOT=/home/USER/caffe <br>
    export PYTHONPATH=/home/USER/caffe/python:$PYTHONPATH

* DIGITS 설치 [참고](https://github.com/NVIDIA/DIGITS/blob/digits-6.0/docs/BuildDigits.md)
  * NVIDIA 드라이버 설치
    ```
    # For Ubuntu 16.04
    CUDA_REPO_PKG=http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_8.0.61-1_amd64.deb
    ML_REPO_PKG=http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1604/x86_64/nvidia-machine-learning-repo-ubuntu1604_1.0.0-1_amd64.deb
    # Install repo packages
    wget "$CUDA_REPO_PKG" -O /tmp/cuda-repo.deb && sudo dpkg -i /tmp/cuda-repo.deb && rm -f /tmp/cuda-repo.deb
    wget "$ML_REPO_PKG" -O /tmp/ml-repo.deb && sudo dpkg -i /tmp/ml-repo.deb && rm -f /tmp/ml-repo.deb
    # Download new list of packages
    sudo apt-get update
    ```
  * Dependencies
    ```
    sudo apt-get install --no-install-recommends git graphviz python-dev python-flask python-flaskext.wtf python-gevent python-h5py python-numpy python-pil python-pip python-scipy python-tk
    ```
  * DIGITS 소프파일 다운로드
    ```
    # example location - can be customized
    DIGITS_ROOT=~/digits
    git clone https://github.com/NVIDIA/DIGITS.git $DIGITS_ROOT
    ```
  * 파이썬 패키지 설치
    ```
    sudo pip install -r $DIGITS_ROOT/requirements.txt
    ```
  * 플러그인 지원 허용
    ```
    sudo pip install -e $DIGITS_ROOT
    ```
  * 서버 시작
    ```
    ./digits-devserver
    ```
    제대로 실행된 것을 확인하려면 웹에서 0.0.0.0:5000 으로 접속


## TensorFlow 설치
### NVIDIA Driver / CUDA / cuDNN 설치 확인
* NVIDIA Driver v3.84이상 설치여부 확인하기
  ```
  nvidia -smi
  ```
  * 버전이 낮다면 [OS 및 기본 SW 설치](/docs/Install_OS_SW.md) 편 참고
* CUDA v9.0 설치여부 확인하기
  ```
  nvcc --version
  ```
  * 버전이 낮다면 [Jetson TX2 개발을 위한 Jetpack / NVcaffe / DIGITS 설치](/docs/Install_Jetpack.md) 편 참고
* cuDNN v7.0.5 설치여부 확인하기
  ```
  cat /usr/include/cudnn.h | grep CUDNN_MAJOR -A 2
  ```
  * 버전이 낮다면 [Jetson TX2 개발을 위한 Jetpack / NVcaffe / DIGITS 설치](/docs/Install_Jetpack.md) 편 참고
* cuDNN 버전을 v7.0.5로 고정하기
  ```
  sudo apt-mark hold libcudnn7 libcudnn7-dev libcudnn7-doc
  ```

### TensorFlow v1.8 설치 (v1.7부터 tensorRT와 통합)
* 개요
  * 참고 사이트: https://www.tensorflow.org/install/install_linux
  * 안정적인 개발환경을 구축을 위해 Virtualenv 기반 설치  
  * GPU를 사용하는 버전을 중심으로 설명

* CUDA Profiler Tools Interface 설치
  * 설치
    ```
    sudo apt-get install cuda-command-line-tools-9-0

    ```
  * `sudo gedit ~/.bashrc`를 통해 경로 추가
    ```
    export LD_LIBRARY_PATH=${LD_LIBRARY_PATH:+${LD_LIBRARY_PATH}:}/usr/local/cuda/extras/CUPTI/lib64
    ```
* 가상환경 생성
  ```
  virtualenv --system-site-packages ENVNAME # for Python 2.7
  virtualenv --system-site-packages -p python3 ENVNAME # for Python 3.n  
  ```     
* 가상환경 활성화
  ```
  source ~/ENVNAME/bin/activate
  ```
* pip v8.1 이상인지 확인
  ```
  easy_install -U pip
  ```
* 가상환경에서 GPU용 tensorflow 설치
  ```
  pip install --upgrade tensorflow-gpu  # for Python 2.7 and GPU
  pip3 install --upgrade tensorflow-gpu # for Python 3.n and GPU
  ```    
* 설치여부 확인
  * 가산환경 활성화 여부 확인 후 `python` 실행
  * 아래 명령어 코딩
    ```
    import tensorflow as tf
    hello = tf.constant('Hello, TensorFlow!')
    sess = tf.Session()
    print(sess.run(hello))
    ```
  * `Hello, TensorFlow!` 출력되는 지 확인


## Keras 설치(필요 시)
#### Keras 설치
* 설치 안내 원본: https://keras.io/#installation
* HDF5, h5py 설치하기
  ```
  (ENVNAME) pip3 install h5py
  ```
* Graphviz, pydot 설치
  ```
  (ENVNAME) pip3 install graphviz pydot
  ```
* Keras 설치
  ```
  (ENVNAME) pip3 install keras
  ```

# 기계학습 프레임워크 비교
* [딥러닝 프레임워크 비교](https://www.slideshare.net/JunyiSong1/ss-75552936)
* [TensorFlow](https://www.tensorflow.org/)
* [Keras](https://keras.io/)
  * [Keras 개요](https://www.slideshare.net/madvirus/keras-intro)
* [Caffe](http://caffe.berkeleyvision.org/)
* [Deeplearning4j](https://deeplearning4j.org/kr/compare-dl4j-torch7-pylearn)

# 기계학습 이론
* [모두를 위한 머신러닝/딥러닝 동영상 강의(홍콩 과기대 김성훈 교수)](http://hunkim.github.io/ml/)
* [딥러닝 공부방법 from 남세동](https://www.facebook.com/dgtgrade/posts/1672920599433466)

# Ubuntu 기본
## Ubuntu 기본 명령어 [[참고](http://yahweh0.blog.me/)]
* `ls` 디렉토리 검색
* `cd DIRECTORYNAME` 디렉토리 내로 진입
* `./FILENAME` 파일 실행
* `su` root 권한
* `sudo COMMAND` 부분 root 권한
* `pwd` 현재 작업하고 있는 디렉토리의 전체 경로
* `mkdir` 디렉토리 생성 명령어
* `rmdir` 디렉토리 삭제 명령어
* `cp` 파일 복사하기
* `rm` 파일 지우기
* `chmod` 파일 권한 바꾸기
* `cmp` 파일 비교하기
## Ubuntu apt-get 명령어 [[참고](https://blog.outsider.ne.kr/346)]
* apt를 이용해서 설치된 deb패키지는 /var/cache/apt/archive/ 에 설치된다.
* 설치된 패키지 정보 확인
  ```
  dpkg -l
  dpkg -l | grep PACKAGESUBNAME
  ```
* 패키지 인덱스 정보 업데이트: apt-get은 인덱스를 가지고 있는데 이 인덱스는 /etc/apt/sources.list에 있다. 이곳에 저장된 저장소에서 사용할 패키지의 정보를 얻는다.
  ```
  sudo apt-get update
  ```
* 설치된 패키지 업그레이드: 설치되어 있는 패키지를 모두 새버전으로 업그레이드 한다.
  ```
  sudo apt-get upgrade
  sudo apt-get dist-upgrage (의존성 검사하며 설치하기)
  ```
* 패키지 설치
  ```
  sudo apt-get install PACKAGENAME
  ```
* 패키지 재설치
  ```
  sudo apt-get --reinstall install PACKAGENAME
  ```
* 패키지 삭제 (설정파일 유지)
  ```
  sudo apt-get remove PACKAGENAME
  ```
* 패키지 완전 삭제 
  ```
  sudo apt-get purge PACKGENAME (설정파일까지 모두 지움)
  ```
* 패키지 소스코드 다운로드
  ```
  sudo apt-get source PACKAGENAME
  sudo apt-get build-dep PACKGENAME (다운로드한 소스코드를 의존성에 맞춰(?) 빌드)
  ```
* 패키지 검색 (PACKAGENAME를 포함한 패키지)
  ```
  sudo apt-cache search PACKAGENAME
  ```
* 패키지 정보 보기
  ```
  sudo apt-cache show PACKAGENAME
  ```
## .deb 파일 설치하기
* .deb 파일이 있는 디렉토리로 이동하여 아래 명령어 실행
  ```
  sudo dpkg -i FILENAME.deb
  ```
* 파일명이 복잡할 경우에는 파일명을 대충 입력하고 Tab키를 누르면 자동완성기능을 활용할 수 있다.
## virtualenv 설치하기 [[참고](https://gist.github.com/Geoyi/d9fab4f609e9f75941946be45000632b)]
* pip 설치
  ```
  sudo apt-get install python-pip
  sudo apt-get install python3-pip
  ```
* pip를 통해 virtualenv 설치하기
  ```
  sudo pip intstall virtualenv
  sudo pip3 intstall virtualenv
  ```
*  가상환경(virtual environment) 생성하기
  ```
  virtualenv ENVNAME
  virtualenv -p /usr/bin/python3 ENVNAME
  ```
* 가상환경 활성화
  ```
  source ENVNAME/bin/activate
  ```
* 가상환경 비활성화
  ```
  deactivate
  ```
## 하드 자동으로 마운트시키기
* 하드드라이브 설치 후 확인
  ```
  sudo fdisk -l
  ```
* uuid 확인
  ```
  sudo blkid
  ```
* 마운트할 디렉토리 생성
  ```
  sudo mkdir /home/USER/MNTNAME
  ```
* fstab 파일에 파티션 추가
  ```
  sudo gedit /etc/fstab
  UUID=.... /home/USER/MNTNAME ext4 defaults 0 0
  ```
* 마운트 확인
  ```
  sudo mount -a
  df -h
  ```
## 우분투에서 조이스틱 설정하기
* 조이스틱 관련 패키지 설치하기
```
sudo apt-get joystick
```
* 각 축과 버튼들의 값이 올라오는 지 확인하기
```
jstest /dev/input/js0
```
* 조이스틱 USB ID 확인하기
  * 아래의 명령어를 통해 연결된 USB 장비들의 명칭과 16진수로 표현된 ID를 확인할 수 있다.
    ```
    lsusb
    ```
